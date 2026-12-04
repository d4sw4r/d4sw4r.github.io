---
title: "Talos Linux on Hetzner Bare Metal with Cilium – Part 6: Backups You Actually Restore"
description: "Back up persistent volumes with VolSync and restic to Hetzner Object Storage, protect the bucket against a compromised cluster, and let the cluster prove every month that the backup can be restored."
date: 2026-12-04 09:00 +0100
categories: [kubernetes, talos]
tags: [talos, kubernetes, volsync, restic, backup, longhorn, hetzner, fluxcd, sops, disaster-recovery]
image:
  path: /assets/img/talos-volsync-backups.png
  alt: Persistent volume backups with VolSync and restic to Hetzner Object Storage, with an automated monthly restore test
---

In **[Part 1]({% post_url 2026-11-19-talos-hetzner-bare-metal-cilium %})** to **[Part 5]({% post_url 2026-11-29-talos-tailscale-invisible-cluster %})** we built a single-node Talos cluster on Hetzner bare metal, put it under Flux, encrypted every secret with SOPS, made upgrades boring, and hid the management APIs in a tailnet.

Since **[Part 3]({% post_url 2026-11-21-talos-flux-sops-age-secrets %})** I've been repeating one sentence: *the cluster is one repository plus one key*. That's true for everything Kubernetes knows about. It's not true for the data your apps write. The Home Assistant history, the Paperless documents, the Vaultwarden vault: all of that lives on a Longhorn volume on one NVMe disk in one server. Git can recreate the cluster in minutes. It can't recreate a single file of that data.

This part closes the gap, and it doesn't stop at "a backup job runs every night". A backup you've never restored is a hope, not a backup. So the cluster restores its own backups every month and tells me when it can't.

This part covers:

- 👉 the **snapshot plumbing** Longhorn needs: CSI snapshot CRDs, the snapshot controller, a `VolumeSnapshotClass`
- 👉 **VolSync + restic**: nightly, encrypted, deduplicated backups of each PVC to **Hetzner Object Storage**
- 👉 a bucket setup that survives a **compromised cluster** running `restic forget --prune`
- 👉 an **automated monthly restore test** that restores the latest backup into a scratch volume, checks that the data is actually usable, and reports to a dead man's switch
- 👉 the **runbook** for the real thing

## Why VolSync and restic?

There are three common ways to back up volumes on Kubernetes:

| Tool | What it backs up | Why I didn't pick it |
|---|---|---|
| Longhorn backup target | Longhorn volumes, block-level | Tied to Longhorn; restores need a working Longhorn |
| Velero | Kubernetes objects **and** volumes | The objects are already in Git; I only need the data |
| **VolSync** | Individual PVCs, file-level via restic | — |

VolSync fits this series because it does exactly one thing: it moves PVC contents somewhere else, and it's configured with two CRDs per volume that live in Git next to the app. The backups are **plain restic repositories**. If the cluster, VolSync, and Longhorn are all gone, I can still restore any file from my laptop with the `restic` CLI. No Kubernetes needed.

## Step 1: Snapshot Plumbing

VolSync doesn't back up a live volume directly. It first takes a **CSI snapshot**, clones it into a temporary PVC, and runs restic against that. The backup is point-in-time consistent, and the app keeps running.

Longhorn supports CSI snapshots, but Talos doesn't ship the snapshot CRDs or the snapshot controller. They come from the `kubernetes-csi/external-snapshotter` project. Use the version that matches the `csi.snapshotter` image tag in your Longhorn chart values (`v8.4.0` for current Longhorn releases). Flux can pull them straight from the upstream tag:

```yaml
# clusters/talos-hetzner/snapshot-controller.yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: external-snapshotter
  namespace: flux-system
spec:
  interval: 24h
  url: https://github.com/kubernetes-csi/external-snapshotter
  ref:
    tag: v8.4.0
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: snapshot-crds
  namespace: flux-system
spec:
  interval: 1h
  sourceRef:
    kind: GitRepository
    name: external-snapshotter
  path: ./client/config/crd
  prune: false   # never delete CRDs (and with them every VolumeSnapshot)
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: snapshot-controller
  namespace: flux-system
spec:
  interval: 1h
  dependsOn:
    - name: snapshot-crds
  sourceRef:
    kind: GitRepository
    name: external-snapshotter
  path: ./deploy/kubernetes/snapshot-controller
  prune: true
```

The upstream manifests deploy the controller to `kube-system`. Make `infra-controllers` from Part 2 depend on `snapshot-controller` so VolSync never starts without it.

Then tell Kubernetes how to take a Longhorn snapshot. `type: snap` creates an in-cluster Longhorn snapshot, which is fast and exactly what we need as the source for restic:

```yaml
# infrastructure/configs/longhorn-snapshot-class.yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: longhorn-snapshot-vsc
driver: driver.longhorn.io
deletionPolicy: Delete
parameters:
  type: snap
```

## Step 2: Install VolSync

```yaml
# infrastructure/controllers/volsync.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: volsync-system
---
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: backube
  namespace: volsync-system
spec:
  interval: 24h
  url: https://backube.github.io/helm-charts/
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: volsync
  namespace: volsync-system
spec:
  interval: 30m
  chart:
    spec:
      chart: volsync
      version: "0.17.0"
      sourceRef:
        kind: HelmRepository
        name: backube
```

Renovate from Part 4 will pick up new chart versions. VolSync 0.17 ships restic 0.19.1, which is also what I'd use on the laptop for manual restores.

## Step 3: An Off-Site Bucket That Survives a Bad Day

The server runs in Falkenstein (`fsn1`), so the bucket goes to **Hetzner Object Storage in Nuremberg** (`nbg1`). Same provider, different data center park: a fire or a flood in Falkenstein doesn't take both.

Two decisions here matter more than the backup tool:

**1. A separate Hetzner project for backups.** Object Storage credentials apply to the whole project. If the backup bucket lives in its own project, the keys in the cluster can't touch anything else, and the keys you use for other things can't touch the backups.

**2. Versioning plus a lifecycle rule.** The cluster needs write access to the bucket, so whoever owns the cluster owns those credentials. With versioning enabled, a `restic forget --prune` from a compromised cluster doesn't destroy data. It only creates delete markers, and the old versions stay around for 30 days:

```bash
export AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=...
S3="--endpoint-url https://nbg1.your-objectstorage.com --region nbg1"

aws s3api create-bucket --bucket d4s-k8s-backups $S3
aws s3api put-bucket-versioning --bucket d4s-k8s-backups \
  --versioning-configuration Status=Enabled $S3

cat > lifecycle.json <<'EOF'
{
  "Rules": [
    {
      "ID": "expire-old-versions",
      "Status": "Enabled",
      "Filter": { "Prefix": "" },
      "NoncurrentVersionExpiration": { "NoncurrentDays": 30 }
    }
  ]
}
EOF
aws s3api put-bucket-lifecycle-configuration --bucket d4s-k8s-backups \
  --lifecycle-configuration file://lifecycle.json $S3
```

Restic's own pruning still works as usual. The pruned data just lingers as old versions for 30 days before the lifecycle rule really deletes it. That costs a bit of storage and buys a month of "undo".

> Versioning protects against deletion through **restic**. Someone holding the keys can still delete object versions directly through the S3 API. If that's in your threat model, use **Object Lock** (it has to be enabled when the bucket is created and conflicts with restic's pruning), or keep a second copy with credentials the cluster never sees, for example a monthly `restic copy` from your laptop to another provider.
{: .prompt-warning }

## Step 4: Back Up a Volume

My example is **Home Assistant**: a 5 GiB Longhorn PVC called `home-assistant-config` in the namespace `home-assistant`, with the SQLite recorder database `home-assistant_v2.db` in it. Swap in your own app; the pattern is the same.

Every PVC gets its own restic repository path and its own secret. The secret follows the Part 3 convention, so the `-secret.yaml` suffix makes SOPS encrypt only `stringData`:

```yaml
# apps/talos-hetzner/home-assistant/restic-secret.yaml (sops-encrypted)
apiVersion: v1
kind: Secret
metadata:
  name: home-assistant-restic
  namespace: home-assistant
stringData:
  RESTIC_REPOSITORY: s3:https://nbg1.your-objectstorage.com/d4s-k8s-backups/home-assistant
  RESTIC_PASSWORD: <output of: openssl rand -base64 48>
  AWS_ACCESS_KEY_ID: <BACKUP_PROJECT_ACCESS_KEY>
  AWS_SECRET_ACCESS_KEY: <BACKUP_PROJECT_SECRET_KEY>
  AWS_DEFAULT_REGION: nbg1
```

The keys are passed to restic as environment variables, and VolSync initializes the repository on the first run.

> The **restic password** encrypts the backup. Lose it, and the backup is random bytes. It's now in Git, encrypted with the age key from Part 3, so "one repository plus one key" stays true, now including your data. Still: put the age key in two places, not one.
{: .prompt-danger }

Now the backup itself:

```yaml
# apps/talos-hetzner/home-assistant/backup.yaml
apiVersion: volsync.backube/v1alpha1
kind: ReplicationSource
metadata:
  name: home-assistant
  namespace: home-assistant
spec:
  sourcePVC: home-assistant-config
  trigger:
    schedule: "17 3 * * *"          # every night at 03:17
  restic:
    repository: home-assistant-restic
    copyMethod: Snapshot
    volumeSnapshotClassName: longhorn-snapshot-vsc
    storageClassName: longhorn
    cacheCapacity: 2Gi
    pruneIntervalDays: 7
    retain:
      daily: 7
      weekly: 4
      monthly: 6
```

What the fields mean:

- **`copyMethod: Snapshot`**: take a CSI snapshot first, restore it into a temporary PVC, and back up that. The backup sees the volume as it was at 03:17, even if Home Assistant writes to it during the upload.
- **`schedule`** at an odd minute: if every backup in the world starts at `0 3 * * *`, so does every load spike. When you have several apps, spread them over the night.
- **`retain`**: 7 dailies, 4 weeklies, 6 monthlies. Restic deduplicates, so 17 restore points of a slowly changing volume cost barely more than one.
- **`pruneIntervalDays`**: `restic forget` runs after every backup, but the expensive `prune` (repacking data) only weekly.

After the first night, the status tells you how it went:

```bash
kubectl -n home-assistant get replicationsource home-assistant \
  -o jsonpath='{.status.lastSyncTime}{"  "}{.status.latestMoverStatus.result}{"\n"}'
```

> A snapshot of a running database is **crash-consistent**: it's what the disk would look like if the power went out at that moment. SQLite in WAL mode is designed to survive exactly that, which is one reason the restore test below checks the database's integrity. For PostgreSQL, don't back up the volume. Use the database's own tooling, for example CloudNativePG's backups to object storage.
{: .prompt-info }

## Step 5: The Cluster Restores Its Own Backup Every Month

Now the part most backup setups skip. On the first of every month, VolSync restores the latest backup into a separate scratch volume, and a job checks whether the result is **usable**, not just whether some bytes arrived.

### The scratch volume and the scheduled restore

```yaml
# apps/talos-hetzner/home-assistant/restore-test.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: home-assistant-restore-test
  namespace: home-assistant
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: longhorn
  resources:
    requests:
      storage: 5Gi
---
apiVersion: volsync.backube/v1alpha1
kind: ReplicationDestination
metadata:
  name: home-assistant-restore-test
  namespace: home-assistant
spec:
  trigger:
    schedule: "0 4 1 * *"           # 1st of the month, 04:00
  restic:
    repository: home-assistant-restic
    destinationPVC: home-assistant-restore-test
    copyMethod: Direct
    enableFileDeletion: true
    cacheCapacity: 2Gi
```

- **`copyMethod: Direct`** restores straight into the PVC we created. It's not a snapshot, it's just a volume with last night's data in it.
- **`enableFileDeletion: true`** removes files that aren't in the backup. Without it, last month's restore would still be in the volume, and a restore that silently restored nothing would look fine.
- No `previous` and no `restoreAsOf`: we always test the **latest** backup, because that's the one you'd need.

### The check

Two hours later, a CronJob mounts the scratch volume read-only and checks what a human would check:

1. The database file exists and isn't empty.
2. SQLite's `integrity_check` says `ok`. The file is a working database, not just a file with the right name.
3. The newest row in the `states` table is less than 26 hours old. So the restored data is **from last night**, which also proves the nightly backups are still running.

If all three pass, it pings a dead man's switch. If anything fails, it pings the failure URL. If the job doesn't run at all, the dead man's switch notices that it never heard anything.

```yaml
# apps/talos-hetzner/home-assistant/restore-check.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: home-assistant-restore-check
  namespace: home-assistant
spec:
  schedule: "0 6 1 * *"             # two hours after the restore
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      backoffLimit: 0
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: check
              image: alpine:3.25
              envFrom:
                - secretRef:
                    name: restore-check   # HC_URL, sops-encrypted
              command: ["/bin/sh", "-c"]
              args:
                - |
                  set -eu
                  trap 'curl -fsS -m 10 --retry 3 "$HC_URL/fail" >/dev/null || true' EXIT
                  apk add --no-cache sqlite curl >/dev/null

                  # Work on a copy: the volume is read-only and SQLite wants to touch -wal/-shm
                  cp /restore/home-assistant_v2.db* /tmp/
                  DB=/tmp/home-assistant_v2.db
                  test -s "$DB"

                  result=$(sqlite3 "$DB" 'PRAGMA integrity_check;')
                  echo "integrity_check: $result"
                  [ "$result" = "ok" ]

                  newest=$(sqlite3 "$DB" 'SELECT CAST(MAX(last_updated_ts) AS INTEGER) FROM states;')
                  age=$(( $(date +%s) - newest ))
                  echo "newest state is ${age}s old"
                  [ "$age" -lt 93600 ]          # 26 hours

                  trap - EXIT
                  curl -fsS -m 10 --retry 3 "$HC_URL" >/dev/null
                  echo "restore test passed"
              volumeMounts:
                - name: restore
                  mountPath: /restore
                  readOnly: true
          volumes:
            - name: restore
              persistentVolumeClaim:
                claimName: home-assistant-restore-test
                readOnly: true
```

`HC_URL` is a check on [healthchecks.io](https://healthchecks.io) (or a self-hosted instance), configured with a period of one month and a grace time of one day. It goes into a SOPS-encrypted `restore-check-secret.yaml` like every other secret.

The trick is the `trap`: the failure ping is armed from the first line, and it's only disarmed right before the success ping. Whatever breaks, whether it's a missing file, a corrupt database, stale data, or `apk` not reaching the internet, ends in a failure notification, not in silence.

> The check is app-specific on purpose. "The restore job exited 0" proves that restic works. "The database opens and contains last night's data" proves that **your backup** works. For a file-based app like Paperless, check that a known document exists and the newest file is recent. For Vaultwarden, run `integrity_check` on `db.sqlite3`.
{: .prompt-tip }

### Monitoring the nightly backups too

The monthly test catches a broken backup within a month. For faster feedback, VolSync exports Prometheus metrics. If you scrape them (the metrics endpoint is protected by default, and Prometheus needs the `volsync-metrics-reader` ClusterRole), one rule covers every volume:

{% raw %}
```yaml
# infrastructure/configs/volsync-alerts.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: volsync
  namespace: volsync-system
spec:
  groups:
    - name: volsync
      rules:
        - alert: VolSyncVolumeOutOfSync
          expr: volsync_volume_out_of_sync == 1
          for: 2h
          labels:
            severity: warning
          annotations:
            summary: "Backup {{ $labels.obj_namespace }}/{{ $labels.obj_name }} is out of sync"
```
{% endraw %}

## Step 6: The Runbook for the Real Thing

A backup strategy isn't complete until you've written down how to use it, while you're calm. Here are mine.

### "I broke my Home Assistant config"

The cluster is fine, only the data is bad. Stop the app, restore into the real PVC, start the app:

```bash
flux suspend kustomization apps
kubectl -n home-assistant scale deployment home-assistant --replicas=0

cat <<'EOF' | kubectl apply -f -
apiVersion: volsync.backube/v1alpha1
kind: ReplicationDestination
metadata:
  name: home-assistant-rescue
  namespace: home-assistant
spec:
  trigger:
    manual: rescue-1
  restic:
    repository: home-assistant-restic
    destinationPVC: home-assistant-config
    copyMethod: Direct
    enableFileDeletion: true
    previous: 1        # 0 = latest, 1 = the one before, ...
EOF

kubectl -n home-assistant wait replicationdestination home-assistant-rescue \
  --for=jsonpath='{.status.lastManualSync}'=rescue-1 --timeout=30m

kubectl -n home-assistant delete replicationdestination home-assistant-rescue
flux resume kustomization apps
```

`previous` and `restoreAsOf` (an RFC 3339 timestamp like `2026-12-01T03:00:00Z`) choose an older restore point. `flux resume` brings the Deployment back to the replica count in Git.

### "The server is gone"

1. Rebuild the cluster from Git (Part 3). Flux recreates every app, **with empty volumes**.
2. Before that happens, suspend the apps: `flux suspend kustomization apps` right after `flux bootstrap`.
3. For each app, run the rescue procedure above against the freshly created PVC.
4. `flux resume kustomization apps`.

For a fresh cluster there's an even nicer option: VolSync's **volume populator**. A PVC whose `dataSourceRef` points to a `ReplicationDestination` (with `copyMethod: Snapshot`) stays `Pending` until the restore is done, and then comes up already filled with the backup. The app can't start on an empty volume by accident.

### "Everything is gone, including Kubernetes"

Restic doesn't need Kubernetes:

```bash
export RESTIC_REPOSITORY=s3:https://nbg1.your-objectstorage.com/d4s-k8s-backups/home-assistant
export RESTIC_PASSWORD=...  AWS_ACCESS_KEY_ID=...  AWS_SECRET_ACCESS_KEY=...  AWS_DEFAULT_REGION=nbg1

restic snapshots
restic restore latest --target ./home-assistant-restore
```

Get the values with `sops --decrypt apps/talos-hetzner/home-assistant/restic-secret.yaml`. If you can read this repository and you have the age key, you have your data.

## Final Thoughts

The cluster used to be "one repository plus one key, *except your data*". Now the exception is gone:

- **cluster state**: Git (Parts 2–4)
- **secrets**: Git, encrypted with age (Part 3)
- **data**: nightly restic backups in another data center, encrypted, versioned, with a 30-day undo
- **proof**: a monthly restore test that checks the data is usable and alerts on failure *and* on silence

The restore test is the part I'd keep if I had to drop everything else. Backups rarely fail loudly. They fail quietly, for months: an expired credential, a full bucket, a renamed path. Having the cluster restore its own backup once a month turns that from a surprise during an outage into a notification on a quiet Tuesday.

Next up: observability. Talos, Cilium, and Hubble metrics in one kube-prometheus-stack, alerts that are worth waking up for, and the VolSync rule from this part wired into it properly.

Happy restoring 💾
