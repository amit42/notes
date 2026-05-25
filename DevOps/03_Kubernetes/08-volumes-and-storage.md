# 3.8 — Volumes and Persistent Storage

> Pods are ephemeral. Anything written to a container's filesystem disappears when the Pod dies. To persist data — databases, uploaded files, write-once-read-many — you mount **Volumes** into Pods. K8s separates "I need 50 GB of fast SSD storage" (the request) from "here is an actual EBS volume" (the implementation). This chapter is that abstraction.

## Volume types

K8s supports many volume types. The relevant ones cluster into:

| Category | Examples | Lifetime |
|---|---|---|
| **Ephemeral (in-Pod)** | `emptyDir`, `configMap`, `secret`, `downwardAPI` | Pod lifetime |
| **Node-local** | `hostPath` | Node lifetime |
| **Persistent** | `persistentVolumeClaim` (the modern way) | Independent of any Pod |
| **Network FS** | NFS, CSI volumes (AWS EBS/EFS, GCE PD, Azure Disk, Ceph...) | Independent |

For stateful production workloads, you'll use **PersistentVolumeClaim** (PVC) which is backed by some cloud storage via a **StorageClass**.

## Ephemeral volumes

### emptyDir

A temporary directory created at Pod startup, gone when the Pod dies.

```yaml
spec:
  containers:
  - name: app
    image: myapp:v1
    volumeMounts:
    - name: cache
      mountPath: /cache
  volumes:
  - name: cache
    emptyDir:
      sizeLimit: 1Gi
      medium: Memory     # tmpfs (RAM-backed)
```

Use cases:

- Scratch space for one Pod.
- Shared scratch between containers in a Pod (sidecars).
- In-memory tmpfs for sensitive scratch data.

### hostPath

Mounts a path from the host node into the Pod.

```yaml
volumes:
- name: docker-sock
  hostPath:
    path: /var/run/docker.sock
    type: Socket
```

**Generally avoid.** Couples your Pod to a specific node; security risk; not portable. Legitimate use: DaemonSets accessing node-level resources (log shippers, monitoring agents).

## Persistent volumes — the PVC pattern

The decoupling K8s introduces:

```
   Application Pod
        │
        ▼
   PersistentVolumeClaim (PVC)   ← "I need 50 GB ReadWriteOnce SSD"
        │
        ▼
   PersistentVolume (PV)         ← "Here's a 50 GB EBS volume"
        │
        ▼
   Actual cloud storage (EBS)
```

- **PVC** is what the app asks for ("I need storage with these characteristics").
- **PV** is the actual storage object (an EBS volume, an NFS share, etc).
- **StorageClass** is the policy ("how to provision when a PVC asks").

In modern dynamic provisioning, you just write a PVC and the StorageClass automatically creates a matching PV.

### PVC example

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pgdata
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 50Gi
```

```yaml
# Use in a Pod
spec:
  containers:
  - name: postgres
    image: postgres:16
    volumeMounts:
    - name: data
      mountPath: /var/lib/postgresql/data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: pgdata
```

K8s sees the PVC, the StorageClass `gp3` provisions an EBS gp3 volume, attaches it to the node, mounts it into the Pod.

### Access modes

```
   ReadWriteOnce   (RWO)  — one node only. EBS, GCE PD, Azure Disk. Most common.
   ReadOnlyMany    (ROX)  — many nodes, read-only.
   ReadWriteMany   (RWX)  — many nodes, read-write. EFS, NFS, GlusterFS. Rare.
   ReadWriteOncePod (RWOP) — one Pod, single node. K8s 1.27+.
```

Most cloud block storage (EBS, GCE PD) is RWO — only one Pod at a time. For shared writable storage, use EFS, FSx, or NFS (RWX).

### StorageClasses

A StorageClass describes "how to provision."

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iopsPerGB: "3"
  throughput: "125"
  encrypted: "true"
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

`volumeBindingMode: WaitForFirstConsumer` delays provisioning until a Pod actually uses the PVC — important so the volume gets created in the same AZ as the Pod (an EBS in AZ-a can't attach to a Pod scheduled in AZ-b).

`reclaimPolicy: Delete` deletes the underlying EBS volume when the PVC is deleted. Use `Retain` for production databases where you want manual cleanup.

### Default StorageClass

You can mark one StorageClass as default — PVCs without `storageClassName` use it.

```yaml
metadata:
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
```

In managed K8s, there's usually a default already. Check with `kubectl get sc`.

## CSI — the modern storage interface

CSI (Container Storage Interface) is the standard that storage providers implement. The cloud providers ship CSI drivers:

- **AWS EBS CSI driver** — provisions EBS volumes.
- **AWS EFS CSI driver** — mounts EFS file systems.
- **GCE PD CSI** — GCP Persistent Disk.
- **Azure Disk / File CSI** — Azure storage.

The driver runs as a DaemonSet (node component) + controller (cluster component). When a PVC is created, the controller talks to the cloud API to provision; the node component attaches the volume to the node when scheduled.

## Snapshots

Modern CSI supports snapshots through K8s API:

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: pgdata-snap-2026-05-25
spec:
  volumeSnapshotClassName: ebs-csi
  source:
    persistentVolumeClaimName: pgdata
```

Restoring a snapshot is just a PVC with the snapshot as data source:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pgdata-restored
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: gp3
  dataSource:
    name: pgdata-snap-2026-05-25
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  resources:
    requests:
      storage: 50Gi
```

For databases, snapshot before risky operations; restore is just a fresh Pod with the restored PVC.

## StatefulSet + PVC

Stateful workloads (databases, Kafka, Elastic) use StatefulSet which gives each replica its own PVC.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db        # headless service
  replicas: 3
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
      - name: postgres
        image: postgres:16
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: gp3
      resources:
        requests:
          storage: 50Gi
```

The `volumeClaimTemplates` creates a PVC per replica: `data-db-0`, `data-db-1`, `data-db-2`. Stable identity + stable storage.

## A subtle problem: EBS, AZs, and Pod scheduling

EBS volumes live in a single AZ. If your Pod is scheduled in AZ-a but the EBS volume is in AZ-b, attachment fails.

`volumeBindingMode: WaitForFirstConsumer` solves this for new PVCs — the volume is provisioned in whatever AZ the Pod lands.

But if a node in AZ-a fails and the Pod tries to reschedule in AZ-b, the EBS volume in AZ-a can't follow. The Pod stays Pending.

Mitigation:

- **Multi-AZ databases run with separate replicas per AZ**, each with its own EBS, using app-level replication (Postgres streaming replication, etc).
- **For shared file storage across AZs**, use EFS (RWX).
- **For true HA stateful workloads**, use cloud managed services (RDS, MSK) instead of running on K8s.

## File vs block on K8s

- **EBS (block).** Cheap, fast, single-attach. Good for OS disks, single-node DB data.
- **EFS (file).** Slower, more expensive, multi-attach. Good for legacy apps that need shared FS, build farms, ML training datasets.
- **S3 (object).** Doesn't natively mount as a volume (FUSE adapters exist but are hacks). Use the AWS SDK from your app.

## Backups

PVC content is your responsibility. K8s won't back it up.

Options:

- **Snapshot the underlying disk** via VolumeSnapshot or directly via cloud API.
- **App-level backups** (`pg_dump`, S3 sync) into a separate bucket.
- **Velero** — backs up the cluster + persistent volumes to S3. Good for cluster-wide DR.

For databases, prefer **managed cloud DBs** (RDS, Cloud SQL, Cosmos DB) over running them yourself on K8s — backup, HA, point-in-time recovery are built in.

## Resizing volumes

Modern CSI supports online expansion:

```yaml
# Edit the PVC
spec:
  resources:
    requests:
      storage: 100Gi   # was 50Gi
```

K8s grows the underlying volume; the filesystem resize happens automatically (for ext4/xfs).

Can't shrink. Snapshot + restore to smaller if needed.

## Common pitfalls

- **`hostPath` in production manifests.** Tightly couples Pod to node. Use PVC or DaemonSet.
- **Single-AZ EBS for HA workloads.** A failed AZ strands the volume.
- **Forgetting `reclaimPolicy: Retain` for important data.** Deleting the PVC deletes the EBS volume permanently.
- **`accessMode: ReadWriteMany` on a class that doesn't support it.** PVC stays Pending.
- **Stateful workloads on K8s without operator support.** Vanilla StatefulSet for Postgres = you reinvent the wheel. Use operators (Postgres Operator, MongoDB Operator) or managed cloud DBs.
- **No backups.** PVC content is your data; K8s doesn't back it up.
- **Running databases on K8s "because we can."** Often, RDS is simpler and more reliable.

## Summary

| Concept | One-line |
|---|---|
| `emptyDir` | Ephemeral, Pod lifetime. |
| `hostPath` | Node path. Use rarely. |
| **PVC** | "I need this much storage." |
| **PV** | The actual storage. |
| **StorageClass** | Policy for dynamic provisioning. |
| **CSI** | Driver implementing the volume operations. |
| **VolumeSnapshot** | Snapshot of a PVC. |
| `StatefulSet` + `volumeClaimTemplates` | Per-replica persistent storage. |
| RWO vs RWX | Single-node vs multi-node attach. |
| `WaitForFirstConsumer` | Provision volume in same AZ as Pod. |
| `Retain` reclaim | Keep volume after PVC delete (data safety). |

For real production data: prefer managed cloud DBs over self-hosted on K8s.

Next: [3.9 Namespaces, RBAC, and Resource Quotas](./09-namespaces-rbac.md).
