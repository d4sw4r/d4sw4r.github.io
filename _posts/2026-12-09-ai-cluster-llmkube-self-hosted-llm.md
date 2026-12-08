---
title: "Building My Own AI Cluster – Part 1: Self-Hosted LLMs on Kubernetes with LLMKube"
description: "Run an open-source LLM on your own Kubernetes cluster: hetzner-k3s for the nodes, Flux for GitOps, the LLMKube operator for model lifecycle, and Qwen3-8B served over an OpenAI-compatible API on plain CPUs."
date: 2026-12-09 08:00 +0100
categories: [ai, kubernetes]
tags: [llm, llmkube, kubernetes, k3s, hetzner, fluxcd, llama-cpp, qwen, self-hosted, gitops]
image:
  path: /assets/img/ai-cluster-llmkube.png
  alt: A Kubernetes cluster on Hetzner Cloud running the LLMKube operator, which downloads a Qwen3-8B GGUF model and serves it through llama.cpp as an OpenAI-compatible API
---

For the last few weeks this blog has been all about infrastructure: Talos, Flux, SOPS, Tailscale, backups. That was the foundation. Now I want to put something on it that I actually use every day: **large language models**.

Every AI tool I use talks to someone else's API. That's convenient, but it means my prompts, my notes, and my code leave my network, and the price and the rules can change any day. Open-weight models have become good enough that running one yourself is no longer a science project. So I started a new repository, `ai-cluster`, with one goal: **my own AI platform on Kubernetes, managed with GitOps like everything else.**

This is the first part of a new series. It ends with a real model answering real requests over an OpenAI-compatible API.

This part covers:

- 👉 a small **k3s cluster on Hetzner Cloud**, created with `hetzner-k3s`
- 👉 **LLMKube**, a Kubernetes operator that turns "run this model" into two CRDs
- 👉 a **Flux layout** that doesn't break on the first apply (CRD ordering is the classic trap)
- 👉 **Qwen3-8B** (Apache-2.0) served by llama.cpp **on CPU**, with honest sizing
- 👉 testing the endpoint with `curl` and the OpenAI SDK, and what changes with a GPU

## Why LLMKube?

You can run llama.cpp in a plain Deployment. I did that first. It works until you have to think about the boring parts: where the 5 GB model file is downloaded to, whether every restart downloads it again, how to swap a model without editing container args, and how to scale when two people use it at once.

[LLMKube](https://github.com/defilantech/LLMKube) (Apache-2.0) is an operator that handles exactly that. You describe the **model** and the **service** that serves it, and the operator does the rest:

| CRD | What it describes |
|---|---|
| `Model` | Where the weights come from (`source`), the format (`gguf`), the quantization, and the hardware (`cpu`, `cuda`, `rocm`, `metal`, …) |
| `InferenceService` | Which model to serve, with which runtime (`llamacpp`, `vllm`, …), how many replicas, context size, resources, and how it's exposed |

The operator downloads the model with an init container into a **cache PVC**, starts a `llama-server` pod, and puts a Service with the same name in front of it. The API is OpenAI-compatible, which means every tool that can talk to OpenAI can talk to my cluster. That's the important part for the next posts.

> LLMKube's CRDs are still `v1alpha1`. Fields can change between minor releases, so pin the chart version and read the release notes before you upgrade.
{: .prompt-warning }

## Step 1: The Cluster

The cluster runs on **Hetzner Cloud**, created with [hetzner-k3s](https://github.com/vitobotta/hetzner-k3s). It's a single binary that creates the servers, the private network, the firewall, and a k3s cluster, and it installs the Hetzner cloud controller and **CSI driver** for you. That last point matters: LLMKube needs persistent volumes for the model cache, and hetzner-k3s makes `hcloud-volumes` the default StorageClass.

```bash
brew install vitobotta/tap/hetzner_k3s
hetzner-k3s --version
```

hetzner-k3s needs `kubectl` and `helm` on your `PATH`. The config file stays out of Git (it's in `.gitignore` in my repo), and the API token comes from the environment instead of the file:

```yaml
# cluster_config.yaml (not committed)
config_format_version: 1
cluster_name: ai-cluster
kubeconfig_path: "./kubeconfig"
k3s_version: v1.34.13+k3s1

networking:
  ssh:
    port: 22
    use_agent: false
    public_key_path: "~/.ssh/id_ed25519.pub"
    private_key_path: "~/.ssh/id_ed25519"
  allowed_networks:
    ssh:
      - 203.0.113.10/32   # your own IP, not 0.0.0.0/0
    api:
      - 203.0.113.10/32

masters_pool:
  instance_type: cpx22
  instance_count: 1
  locations:
    - hel1

worker_node_pools:
  - name: inference
    instance_type: ccx33
    instance_count: 1
    location: hel1
```

```bash
export HCLOUD_TOKEN=...   # read/write token of a dedicated Hetzner Cloud project
hetzner-k3s create --config cluster_config.yaml
export KUBECONFIG=$PWD/kubeconfig
kubectl get nodes -o wide
```

### Why a CCX node?

LLM inference on a CPU is limited by **memory bandwidth**: for every generated token, the CPU has to read most of the model weights from RAM once. Shared vCPUs (the `cpx` line) are fine for the control plane, but for inference you want cores that nobody else is using. That's the **CCX** line with dedicated vCPUs:

| Type | vCPU (dedicated) | RAM | Fits |
|---|---|---|---|
| CCX23 | 4 | 16 GB | 3–4B models, 8B gets tight |
| **CCX33** | **8** | **32 GB** | **8B at Q4 with headroom, my choice** |
| CCX43 | 16 | 64 GB | 14B, or several 8B services |

A CCX33 in Helsinki costs around €118 per month excl. VAT at the time of writing. That's not cheap. But the same money buys a lot of API tokens, and the point here is control, not the lowest price. With hetzner-k3s I can also scale the inference pool to zero when I'm not using it.

> **Hetzner Cloud has no GPUs.** The GPU machines (GEX line) are dedicated root servers, not cloud instances. Everything in this part runs on CPU on purpose. More on GPUs at the end.
{: .prompt-info }

## Step 2: Bootstrap Flux

Same as in the Talos series: the cluster pulls its state from Git. My repository is private, so Flux uses a deploy key over SSH:

```bash
flux bootstrap github \
  --owner=d4sw4r \
  --repository=ai-cluster \
  --branch=main \
  --path=clusters/ai-cluster \
  --personal \
  --private
```

## Step 3: A Flux Layout That Survives the First Apply

My first version had everything flat in `clusters/ai-cluster/`: the HelmRepository, the HelmRelease, the `Model`, and the `InferenceService`. Flux applies a directory as **one** Kustomization, with a server-side dry run first. On a fresh cluster the `Model` CRD doesn't exist yet, because the HelmRelease that installs it hasn't run. The dry run fails with `no matches for kind "Model"`, and **nothing** in that directory gets applied, including the HelmRelease that would have fixed it.

The fix is two Kustomizations with an explicit order:

```text
ai-cluster/
├── clusters/ai-cluster/
│   ├── flux-system/          # created by flux bootstrap
│   ├── infrastructure.yaml   # Kustomization → ./infrastructure
│   └── models.yaml           # Kustomization → ./models, dependsOn infrastructure
├── infrastructure/
│   └── llmkube/
│       ├── namespace.yaml
│       ├── helmrepository.yaml
│       └── helmrelease.yaml
└── models/
    ├── namespace.yaml
    └── qwen3-8b/
        ├── model.yaml
        └── inferenceservice.yaml
```

```yaml
# clusters/ai-cluster/infrastructure.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: infrastructure
  namespace: flux-system
spec:
  interval: 1h
  path: ./infrastructure
  prune: true
  wait: true          # Ready only when the HelmRelease is Ready, i.e. the CRDs exist
  timeout: 10m
  sourceRef:
    kind: GitRepository
    name: flux-system
```

```yaml
# clusters/ai-cluster/models.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: models
  namespace: flux-system
spec:
  dependsOn:
    - name: infrastructure
  interval: 1h
  path: ./models
  prune: true
  sourceRef:
    kind: GitRepository
    name: flux-system
```

`wait: true` is the important line: the `infrastructure` Kustomization only turns Ready once the LLMKube HelmRelease is Ready, and only then does Flux start on `models`.

## Step 4: Install the LLMKube Operator

The operator gets its own namespace. The models live in a separate `ai` namespace, so the operator's RBAC and the workloads don't get mixed up.

```yaml
# infrastructure/llmkube/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: llmkube-system
```

```yaml
# infrastructure/llmkube/helmrepository.yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: llmkube
  namespace: llmkube-system
spec:
  interval: 1h
  url: https://defilantech.github.io/LLMKube
```

```yaml
# infrastructure/llmkube/helmrelease.yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: llmkube
  namespace: llmkube-system
spec:
  interval: 1h
  chart:
    spec:
      chart: llmkube
      version: "0.11.1"        # pinned: v1alpha1 CRDs, upgrades are deliberate
      sourceRef:
        kind: HelmRepository
        name: llmkube
  install:
    remediation:
      retries: 3
  upgrade:
    remediation:
      retries: 3
  values:
    modelCache:
      enabled: true
      mode: perService         # see below
      size: 30Gi
```

My first version had no `version:` (it always took the newest chart) and a 1-minute interval. For an alpha operator I want the opposite: a pinned version and an upgrade that happens when I merge a PR. Renovate can open that PR, as shown in the [Talos upgrades post]({% post_url 2026-11-25-talos-upgrades-renovate-gitops %}).

### The model cache: `shared` vs. `perService`

This is the one value you should not leave at its default on a multi-node cluster. LLMKube's default cache mode is `shared`: a single PVC that every InferenceService uses. That's great for deduplication, but with a ReadWriteOnce volume (and Hetzner volumes are RWO) that PVC is attached to **one node**, so every inference pod must land on that node. The chart's own comment says it plainly: the cluster default RWO class only works single-node.

`perService` gives every InferenceService its own RWO cache PVC (`<isvc>-model-cache`) with `WaitForFirstConsumer`. It's created on the node where the inference pod is scheduled. The cost is that two services with the same model each download their own copy. For me that's the better trade-off, and I lowered `size` from the default `100Gi` because Hetzner bills volumes per GB and an 8B Q4 model is about 5 GB.

> The cache PVC is not deleted with the model or by `helm uninstall`. That's intended (re-downloading is slow), but remember it when you clean up a test cluster: Hetzner volumes keep costing money until you delete the PVC.
{: .prompt-tip }

Check the operator after Flux has reconciled:

```bash
flux get kustomizations
kubectl -n llmkube-system get pods
kubectl get crds | grep llmkube.dev
```

## Step 5: Pick a Model

For the first model I wanted something that's useful, fits on a CPU node, and has a license I don't have to read twice. **Qwen3-8B** checks all three boxes:

- **Apache-2.0** license
- strong for its size at reasoning, code, and German (which matters to me)
- supports tool calling, which we'll need later for agents
- an official **GGUF** build from the Qwen team, so no random re-uploads

GGUF is the format llama.cpp runs. **Q4_K_M** is 4-bit quantization. It shrinks the model from ~16 GB (FP16) to about **5 GB**, with a quality loss that's hard to notice for chat. On a CPU, smaller weights also mean faster tokens, because there's less memory to read per token.

## Step 6: The Model

```yaml
# models/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ai
```

```yaml
# models/qwen3-8b/model.yaml
apiVersion: inference.llmkube.dev/v1alpha1
kind: Model
metadata:
  name: qwen3-8b
  namespace: ai
spec:
  source: https://huggingface.co/Qwen/Qwen3-8B-GGUF/resolve/main/Qwen3-8B-Q4_K_M.gguf
  format: gguf
  quantization: Q4_K_M
  hardware:
    accelerator: cpu
```

Compared to my first draft, two things changed:

- `accelerator: cuda` → **`cpu`**. I copied the first version from a GPU example. There's no GPU on Hetzner Cloud, so the service would never start the way I wanted it to.
- `memoryBudget: 24Gi` is **gone**. That field is for LLMKube's Metal agent on Apple Silicon. For in-cluster pods, memory is set on the InferenceService as normal Kubernetes requests.

## Step 7: The InferenceService

```yaml
# models/qwen3-8b/inferenceservice.yaml
apiVersion: inference.llmkube.dev/v1alpha1
kind: InferenceService
metadata:
  name: qwen3-8b
  namespace: ai
spec:
  modelRef: qwen3-8b
  runtime: llamacpp
  replicas: 1
  contextSize: 8192        # tokens per slot; KV cache grows with this
  parallelSlots: 2         # two requests at once
  jinja: true              # chat templates, needed for tool calling
  resources:
    cpu: "6"               # of 8 dedicated vCPUs; no CPU limit
    memory: 10Gi           # weights (~5 GB) + KV cache + llama.cpp overhead
  nodeSelector:
    node.kubernetes.io/instance-type: ccx33
  endpoint:
    type: ClusterIP
    port: 8080
```

A few decisions in here:

- **`contextSize` × `parallelSlots`**: llama.cpp reserves the KV cache up front. For Qwen3-8B at FP16 that's about 1.2 GB per 8k tokens. Two slots with 8k each plus 5 GB of weights fits comfortably into 10 Gi. If you need 32k context, plan the memory before you change the number. The pod gets OOM-killed on start, not when the long prompt arrives.
- **`nodeSelector`**: the Hetzner cloud controller labels every node with its instance type. This keeps the model off the small control-plane node.
- **No CPU limit**: CPU limits on inference cause throttling in the middle of a response. The request reserves the cores, and the node has nothing else to do.
- **`ClusterIP`**: the API has **no authentication** in this setup. Nothing outside the cluster can reach it. When I expose it later, it'll be behind the web UI or the tailnet, never as a public LoadBalancer.

My first draft also had `sidecar.istio.io/inject: "true"` and a `cost-center` label from an example. There's no Istio in this cluster, so they're gone. Copying examples is fine; keeping annotations you don't understand isn't.

Push, and watch the operator work:

```bash
flux reconcile kustomization models --with-source
kubectl -n ai get models,inferenceservices
```

The `Model` goes from `Pending` to `Downloading` to `Ready`. The InferenceService goes through `Creating` and `Progressing` to `Ready`. The first start takes a few minutes, most of it for the 5 GB download from Hugging Face. After that the weights come from the cache PVC.

```bash
kubectl -n ai wait inferenceservice/qwen3-8b \
  --for=jsonpath='{.status.phase}'=Ready --timeout=20m
kubectl -n ai logs deploy/qwen3-8b -c llama-server --tail=20
```

## Step 8: Talk to It

The operator created a Service with the same name as the InferenceService:

```bash
kubectl -n ai port-forward svc/qwen3-8b 8080:8080
```

In a second terminal:

```bash
curl -s http://localhost:8080/v1/models | jq '.data[].id'

curl -s http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {"role": "user", "content": "Explain a Kubernetes operator in two sentences. /no_think"}
    ],
    "max_tokens": 200
  }' | jq -r '.choices[0].message.content'
```

Qwen3 is a hybrid model: by default it "thinks" before it answers, which on a CPU means waiting a while for tokens you don't see. Adding `/no_think` to a message skips that for quick questions. Leave it out when you want the better answer for a hard question.

Because the API is OpenAI-compatible, the official SDK works by changing the base URL:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8080/v1", api_key="not-needed")

resp = client.chat.completions.create(
    model="qwen3-8b",
    messages=[{"role": "user", "content": "Write a haiku about GitOps. /no_think"}],
)
print(resp.choices[0].message.content)
```

Inside the cluster, other apps use `http://qwen3-8b.ai.svc.cluster.local:8080/v1`. That's the URL the web UI will get in the next part.

## How Fast Is It?

Let's be honest: this is not ChatGPT speed. An 8B model at Q4 on 8 dedicated vCPUs gives you **single-digit tokens per second** for generation. That's about reading speed, and it's fine for chat, summaries, and code questions. Prompt processing (reading long input) is the slow part on a CPU. Pasting a 20-page document takes noticeably longer than asking a short question.

Measure it instead of trusting my numbers. The `llmkube` CLI has a benchmark command:

```bash
brew install defilantech/tap/llmkube
llmkube benchmark qwen3-8b -n ai
```

Run it once with `parallelSlots: 1` and once with `2`. Throughput per request drops with more slots, but total throughput usually goes up. Pick based on how many people really use it at the same time.

## What About GPUs?

The CRDs are the same. A GPU version of this model only changes a few lines:

```yaml
# Model
  hardware:
    accelerator: cuda
    gpu:
      enabled: true
      count: 1
```

```yaml
# InferenceService
  resources:
    gpu: 1
```

On the cluster side you need the NVIDIA GPU Operator, and a node with a GPU. At Hetzner that's a dedicated GEX server (the GEX45 with a 24 GB RTX PRO 4000 Blackwell is about €214 per month plus a setup fee), joined to the cluster as an external node. On a GPU, the same 8B model runs at well over ten times the speed, and 24 GB of VRAM opens the door to bigger models. That's a topic for a later part of this series. The CPU version is the cheapest way to learn the stack without committing to a GPU server.

## Final Thoughts

What we have now:

- **hetzner-k3s** cluster on Hetzner Cloud with a dedicated-vCPU inference node
- **Flux** with an `infrastructure` → `models` order that works on a fresh cluster
- **LLMKube 0.11.1**, pinned, with a per-service model cache that works on multi-node RWO storage
- **Qwen3-8B Q4_K_M** served by llama.cpp on CPU, behind an OpenAI-compatible API
- a model swap is now a Git commit: change `source`, push, done

What's missing is anything a non-terminal person would use. A `curl` command is not a chat app.

Next up: **Open WebUI**. We'll give the cluster a proper web interface with accounts, chat history, and document upload, connect it to the in-cluster endpoint, and put it somewhere I can reach from my phone without exposing the model API to the internet.

Happy inferencing 🤖
