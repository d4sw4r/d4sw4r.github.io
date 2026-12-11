---
title: "Building My Own AI Cluster – Part 2: A ChatGPT-Style Web UI with Open WebUI"
description: "Put Open WebUI in front of the LLMKube model from Part 1: Flux-managed Helm release, no bundled Ollama, a NetworkPolicy instead of an API key, and HTTPS access from every device in the tailnet without a public endpoint."
date: 2026-12-12 08:00 +0100
categories: [ai, kubernetes]
tags: [llm, open-webui, llmkube, kubernetes, tailscale, fluxcd, sops, self-hosted, gitops]
image:
  path: /assets/img/ai-cluster-open-webui.png
  alt: Open WebUI connected to an LLMKube-managed Qwen3-8B model inside a Kubernetes cluster, reachable only through a Tailscale ingress
---

In **[Part 1]({% post_url 2026-12-09-ai-cluster-llmkube-self-hosted-llm %})** we built the engine room: a hetzner-k3s cluster, Flux, the LLMKube operator, and Qwen3-8B answering on an OpenAI-compatible endpoint. It works, but the only way to use it was `kubectl port-forward` and `curl`. Nobody in my family is going to do that, and honestly, neither am I on my phone.

This part adds the part people actually see: **[Open WebUI](https://github.com/open-webui/open-webui)**, a self-hosted chat interface that looks and feels like ChatGPT. It has accounts, chat history, document upload, and model selection, and it speaks the OpenAI API, so it plugs straight into LLMKube.

The rule from Part 1 still holds: the model API has no authentication, so it never leaves the cluster. Open WebUI becomes the only way in, and Open WebUI itself is only reachable from my tailnet.

This part covers:

- 👉 the **Open WebUI Helm chart**, pinned and managed by Flux, with the bundled **Ollama and Pipelines turned off**
- 👉 connecting it to the **in-cluster LLMKube endpoint**
- 👉 a **NetworkPolicy** that makes Open WebUI the only client of the model
- 👉 secrets with **SOPS**, and the one Open WebUI setting that logs everyone out when you forget it
- 👉 HTTPS access from laptop and phone through the **Tailscale Kubernetes operator**, with no public ingress
- 👉 tuning for **CPU inference**: which background tasks to switch off

## Why Open WebUI?

There are a handful of self-hosted chat UIs. I picked Open WebUI because:

- it's the most complete one: multi-user with roles, chat history, RAG over uploaded documents, tool calling, and a usable mobile layout
- it talks to **any OpenAI-compatible API**, not only Ollama
- it has an official, actively maintained **Helm chart**
- it stores everything in one volume (SQLite by default), which makes backups simple

The trade-off: it's a big application that moves fast. Version 0.14.0 came out a few days ago with database migrations. That's why the chart version is pinned below, and why upgrades go through a PR.

## The Target Layout

Part 1 split the repository into `infrastructure` and `models` so the CRDs exist before anything uses them. This part adds a third layer for the apps that *use* the models:

```text
ai-cluster/
├── .sops.yaml
├── clusters/ai-cluster/
│   ├── flux-system/
│   ├── infrastructure.yaml   # LLMKube + Tailscale operator
│   ├── models.yaml           # dependsOn: infrastructure
│   └── apps.yaml             # dependsOn: models
├── infrastructure/
│   ├── llmkube/
│   └── tailscale/
│       ├── namespace.yaml
│       ├── helmrepository.yaml
│       ├── helmrelease.yaml
│       └── oauth.sops.yaml
├── models/
│   ├── namespace.yaml
│   └── qwen3-8b/
│       ├── model.yaml
│       ├── inferenceservice.yaml
│       └── networkpolicy.yaml
└── apps/
    └── open-webui/
        ├── namespace.yaml
        ├── helmrepository.yaml
        ├── helmrelease.yaml
        ├── secret.sops.yaml
        └── ingress.yaml
```

## Step 1: Secrets with SOPS

Part 1 had no secrets. Now there are two: the Tailscale OAuth client and Open WebUI's session key. I use the same setup as in **[Part 3 of the Talos series]({% post_url 2026-11-21-talos-flux-sops-age-secrets %})**: an age key, a `sops-age` Secret in `flux-system`, and encrypted files in Git.

```bash
age-keygen -o ai-cluster.agekey
kubectl -n flux-system create secret generic sops-age \
  --from-file=age.agekey=ai-cluster.agekey
```

```yaml
# .sops.yaml
creation_rules:
  - path_regex: .*\.sops\.yaml$
    encrypted_regex: ^(data|stringData)$
    age: age1...   # public key from ai-cluster.agekey
```

Every Kustomization that contains encrypted files needs a `decryption` block. Add it to `infrastructure.yaml` from Part 1, and use it in the new `apps.yaml`:

```yaml
# clusters/ai-cluster/apps.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps
  namespace: flux-system
spec:
  dependsOn:
    - name: models
  interval: 1h
  path: ./apps
  prune: true
  wait: true
  timeout: 10m
  sourceRef:
    kind: GitRepository
    name: flux-system
  decryption:
    provider: sops
    secretRef:
      name: sops-age
```

```yaml
# clusters/ai-cluster/infrastructure.yaml (add to spec)
  decryption:
    provider: sops
    secretRef:
      name: sops-age
```

> Back up `ai-cluster.agekey` somewhere outside the cluster (a password manager works). Without it, the encrypted files in Git are useless when you rebuild the cluster.
{: .prompt-warning }

## Step 2: The Tailscale Operator

I don't want a public ingress for this. A chat UI with document upload is a juicy target, and Open WebUI's login page would be the only thing between the internet and my model. Instead, the **Tailscale Kubernetes operator** gives Open WebUI its own node in my tailnet with a MagicDNS name and a valid TLS certificate. If you read the **[Tailscale identity provider post]({% post_url 2026-11-26-tailscale-identity-provider-homelab %})** or **[Talos Part 5]({% post_url 2026-11-29-talos-tailscale-invisible-cluster %})**, this is the same idea applied to an app.

### Prepare the tailnet

In the Tailscale admin console:

1. Enable **MagicDNS** and **HTTPS certificates** (DNS page). The operator's ingress uses Tailscale Serve, which needs both.
2. Add the operator's tags to the policy file:

```json
"tagOwners": {
  "tag:k8s-operator": [],
  "tag:k8s": ["tag:k8s-operator"]
}
```

3. Create an **OAuth client** in the admin console's settings with write scope for **Devices → Core**, **Keys → Auth Keys**, and **General → Services**, each with the tag `tag:k8s-operator`.

### Install it with Flux

The OAuth credentials go into a SOPS-encrypted Secret, and the HelmRelease reads them with `valuesFrom`. That way they never show up in plain text in the HelmRelease or in Git.

```yaml
# infrastructure/tailscale/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: tailscale
```

```yaml
# infrastructure/tailscale/oauth.sops.yaml (encrypt with: sops -e -i oauth.sops.yaml)
apiVersion: v1
kind: Secret
metadata:
  name: tailscale-oauth
  namespace: tailscale
stringData:
  client_id: "k123456CNTRL"
  client_secret: "tskey-client-..."
```

```yaml
# infrastructure/tailscale/helmrepository.yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: tailscale
  namespace: tailscale
spec:
  interval: 1h
  url: https://pkgs.tailscale.com/helmcharts
```

```yaml
# infrastructure/tailscale/helmrelease.yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: tailscale-operator
  namespace: tailscale
spec:
  interval: 1h
  chart:
    spec:
      chart: tailscale-operator
      version: "1.106.4"
      sourceRef:
        kind: HelmRepository
        name: tailscale
  valuesFrom:
    - kind: Secret
      name: tailscale-oauth
      valuesKey: client_id
      targetPath: oauth.clientId
    - kind: Secret
      name: tailscale-oauth
      valuesKey: client_secret
      targetPath: oauth.clientSecret
  values:
    operatorConfig:
      hostname: ai-cluster-operator
```

After Flux reconciles, the operator shows up as a machine named `ai-cluster-operator`, tagged `tag:k8s-operator`, in the admin console.

## Step 3: Lock Down the Model API

LLMKube has an `endpoint.apiKeySecretRef` field, but in the current release it's only supported for the vLLM and SGLang runtimes, not for llama.cpp. So in Part 1 I kept the Service as `ClusterIP`. That stops the internet, but not every other pod in the cluster. Any pod can send requests and burn CPU on my inference node.

A **NetworkPolicy** fixes that: only pods from the `open-webui` namespace may connect to the model. k3s ships an embedded network policy controller, so policies are enforced without installing anything.

```yaml
# models/qwen3-8b/networkpolicy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-open-webui-only
  namespace: ai
spec:
  podSelector: {}          # every pod in the ai namespace
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: open-webui
      ports:
        - protocol: TCP
          port: 8080
```

`kubectl port-forward` still works for debugging, because it goes through the kubelet and doesn't count as pod-to-pod traffic. When I add monitoring later, the Prometheus namespace gets its own `from` entry.

> This is the reason the model API can stay without a key: the network decides who may talk to it, and that rule is in Git.
{: .prompt-tip }

## Step 4: Open WebUI

### The session secret

Open WebUI signs its login tokens with `WEBUI_SECRET_KEY`. If you don't set it, the container generates one at startup, but it doesn't live on the data volume. After every pod restart there's a new key, and **everyone is logged out**. On Kubernetes, where pods restart for node updates, that gets old fast. Set it yourself:

```bash
openssl rand -hex 32
```

```yaml
# apps/open-webui/secret.sops.yaml (encrypt with: sops -e -i secret.sops.yaml)
apiVersion: v1
kind: Secret
metadata:
  name: open-webui-secrets
  namespace: open-webui
stringData:
  webui-secret-key: "<output of openssl rand -hex 32>"
```

### Namespace and chart source

```yaml
# apps/open-webui/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: open-webui
```

```yaml
# apps/open-webui/helmrepository.yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: open-webui
  namespace: open-webui
spec:
  interval: 1h
  url: https://helm.openwebui.com
```

### The HelmRelease

The chart's defaults are made for a "one command and you have everything" install. That's the opposite of what we want here: **Ollama and Pipelines are enabled by default**, and the websocket setup deploys a Redis. With LLMKube we already have a model server, and with a single replica Open WebUI's in-memory websocket manager is enough.

```yaml
# apps/open-webui/helmrelease.yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: open-webui
  namespace: open-webui
spec:
  interval: 1h
  chart:
    spec:
      chart: open-webui
      version: "19.0.0"        # Open WebUI v0.14.0
      sourceRef:
        kind: HelmRepository
        name: open-webui
  install:
    remediation:
      retries: 3
  upgrade:
    remediation:
      retries: 3
  values:
    # We already have a model server, don't install another one
    ollama:
      enabled: false
    pipelines:
      enabled: false

    # One replica: the built-in websocket manager is enough, no Redis
    websocket:
      enabled: true
      manager: ""
      redis:
        enabled: false

    # The LLMKube service from Part 1
    openaiBaseApiUrl: "http://qwen3-8b.ai.svc.cluster.local:8080/v1"
    openaiApiKey: "not-needed"   # llama.cpp doesn't check it; access is the NetworkPolicy

    persistence:
      enabled: true
      size: 10Gi                 # Hetzner volumes start at 10 GB

    resources:
      requests:
        cpu: 250m
        memory: 1Gi
      limits:
        memory: 2Gi

    extraEnvVars:
      - name: WEBUI_URL
        value: "https://chat.your-tailnet.ts.net"
      - name: WEBUI_SECRET_KEY
        valueFrom:
          secretKeyRef:
            name: open-webui-secrets
            key: webui-secret-key
      # CPU inference: don't spend model time on background tasks
      - name: ENABLE_TAGS_GENERATION
        value: "False"
      - name: ENABLE_FOLLOW_UP_GENERATION
        value: "False"
```

With persistence on the local provider, the chart creates a **StatefulSet** with one PVC named `open-webui`. That volume holds the SQLite database, uploaded files, and the embedding model for document search. Everything worth backing up is in there, so it's a perfect candidate for the VolSync setup from **[Talos Part 6]({% post_url 2026-12-04-talos-volsync-restic-backups %})**.

The chart sets `ENABLE_OLLAMA_API=False` automatically once Ollama is disabled and no Ollama URLs are configured. You won't see a broken Ollama connection in the settings.

### Why turn off tags and follow-ups?

After every answer, Open WebUI asks the model for more: a chat title, tags, and suggested follow-up questions. Each of those is a full generation. On a GPU you don't notice. On my CPU node, where Part 1 configured two parallel slots, those background requests take a slot away from the next real question. I keep the title generation (it makes the chat history usable) and turn the rest off.

> Most of these settings are **persistent config**: Open WebUI reads the environment variable on the first start, saves it in its database, and from then on the database wins. Changing `ENABLE_TAGS_GENERATION` in Git later does nothing. Think of the env vars as bootstrap values and change them in **Admin Panel → Settings** afterwards. The same applies to the model URL.
{: .prompt-warning }

## Step 5: The Ingress

```yaml
# apps/open-webui/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: open-webui
  namespace: open-webui
spec:
  ingressClassName: tailscale
  defaultBackend:
    service:
      name: open-webui
      port:
        number: 80
  tls:
    - hosts:
        - chat
```

`ingressClassName: tailscale` hands the Ingress to the operator. It starts a small proxy pod, registers it in the tailnet as `chat`, and gets a certificate for `chat.<your-tailnet>.ts.net`. There's no LoadBalancer, no open port on the Hetzner firewall, and no DNS record on the internet.

Push everything and watch Flux work through the three layers:

```bash
flux reconcile source git flux-system
flux get kustomizations --watch
```

```bash
kubectl -n open-webui rollout status statefulset/open-webui --timeout=10m
kubectl -n open-webui get ingress open-webui
```

The `ADDRESS` column shows the MagicDNS name. The first certificate request takes a minute, so the first page load can be slow.

## Step 6: First Login

Open `https://chat.<your-tailnet>.ts.net` on any device in the tailnet. The **first account you create becomes the admin**. Do that right away. As long as signups are open, anyone in your tailnet could be first.

Then lock it down in **Admin Panel → Settings → General**:

- **Enable New Sign Ups**: off, if only you use it. Or leave it on. New accounts get the role `pending` by default and can't do anything until you approve them. That's how I add family members.
- **Default model**: `qwen3-8b`. With only one model there's nothing to choose, but it saves a click.

Now ask something. The answer streams in at the same speed as the `curl` test from Part 1, because it's the same model on the same CPU. The difference is that it now has chat history, Markdown rendering, and copy buttons for code blocks.

### Talking to documents

Drag a PDF into the chat, and Open WebUI splits it, embeds it, and gives the relevant parts to the model as context. The embedding runs **inside the Open WebUI pod** with `sentence-transformers/all-MiniLM-L6-v2`, which is downloaded from Hugging Face on first use. That's why I gave the pod 2 GiB of memory. On a CPU, a 30-page PDF takes a few seconds to embed and a lot longer for the model to read: an 8B model needs to process every retrieved chunk before it writes the first word. Short, specific documents work best.

### Phone

The Tailscale app on the phone plus the URL is all it takes. Open WebUI works as a progressive web app: "Add to Home Screen" gives you an icon that opens it full-screen. It feels like a native app, and it's my own model on my own hardware.

## Troubleshooting

**"No models available" in the model picker.** Open WebUI can't reach the endpoint. Check from inside its pod:

```bash
kubectl -n open-webui exec statefulset/open-webui -- \
  curl -s http://qwen3-8b.ai.svc.cluster.local:8080/v1/models
```

If that times out, look at the NetworkPolicy: the namespace label must match exactly. If you changed the URL in Git after the first start, remember the persistent config: fix it under **Admin Panel → Settings → Connections**.

**Everyone gets logged out after a restart.** `WEBUI_SECRET_KEY` isn't set, or the Secret wasn't decrypted. Check that the `apps` Kustomization has the `decryption` block.

**The Ingress has no address.** Look at the operator logs (`kubectl -n tailscale logs deploy/operator`). The usual causes are a missing `tagOwners` entry or an OAuth client without the `tag:k8s-operator` tag.

**Answers are slow or stop in the middle.** Open WebUI keeps the connection open while the model generates, and on CPU a long answer can take minutes. Check the llama.cpp logs first (`kubectl -n ai logs deploy/qwen3-8b -c llama-server`): they show how many tokens the prompt had and whether both slots were busy. A long chat history plus a document can get close to the `contextSize` from Part 1, so start a new chat for a new topic.

## Final Thoughts

What we have now:

- **hetzner-k3s** + **Flux** with three layers: `infrastructure` → `models` → `apps`
- **LLMKube** serving **Qwen3-8B** on CPU, reachable **only** from Open WebUI through a NetworkPolicy
- **Open WebUI 0.14.0**, pinned, without the bundled Ollama, Pipelines, or Redis
- secrets in Git with **SOPS**, including the session key that keeps people logged in
- **HTTPS from every device in my tailnet** through the Tailscale operator, with nothing exposed to the internet

That's a private ChatGPT. It's slower than the real one, but every prompt and every uploaded document stays on a server I control.

Next up: **more than one model**. A small, fast model for quick questions and background tasks, the 8B model for real work, and an embedding model served by LLMKube instead of inside the Open WebUI pod. Then Open WebUI's task model can move to the small one, and the big model only does what it's good at.

Happy chatting 💬
