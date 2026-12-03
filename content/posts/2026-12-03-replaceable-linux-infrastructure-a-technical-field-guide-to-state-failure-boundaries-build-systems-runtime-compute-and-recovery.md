---
title: 'Replaceable Linux Infrastructure: A Technical Field Guide to State, Failure Boundaries, Build Systems, Runtime Compute and Recovery'
date: 2026-12-03T10:41:00
draft: false
description: |-
  Mental model: design around state ownership, not around machines
  The most useful way to reason about Linux infrastructure is not “which server should run this service?” but “what state exists, who owns it, what may be destroyed, what must survive, and what boundary contains each failure?” A machine, VM, container, process, filesystem, volume, cache and database are different kinds of boundary. None of them is automatically a durability boundary, and none of them becomes one merely because it has been labelled “persistent”.

  This report deliberately abstracts away from the fleet-specific hosts, products, capacities and migration steps in the supplied brief. The brief is used only to motivate the general architectural questions: independently replaceable compute, state classification, build/runtime isolation, recovery, lifecycle, garbage collection and failure testing.
---

# Replaceable Linux Infrastructure: A Technical Field Guide to State, Failure Boundaries, Build Systems, Runtime Compute and Recovery

## Mental model: design around state ownership, not around machines

The most useful way to reason about Linux infrastructure is not “which server should run this service?” but **“what state exists, who owns it, what may be destroyed, what must survive, and what boundary contains each failure?”** A machine, VM, container, process, filesystem, volume, cache and database are different kinds of boundary. None of them is automatically a durability boundary, and none of them becomes one merely because it has been labelled “persistent”.

This report deliberately abstracts away from the fleet-specific hosts, products, capacities and migration steps in the supplied brief. The brief is used only to motivate the general architectural questions: independently replaceable compute, state classification, build/runtime isolation, recovery, lifecycle, garbage collection and failure testing. fileciteturn0file0

The central model is:

```text
                         DESIRED STATE
              Git / configuration / image definitions
                              │
                              ▼
                    ┌──────────────────┐
                    │   Control plane  │
                    │ scheduling, CI,  │
                    │ deployment state │
                    └────────┬─────────┘
                             │ jobs / desired state
                  ┌──────────┴───────────┐
                  ▼                      ▼
        ┌─────────────────┐    ┌─────────────────┐
        │ Build workers   │    │ Runtime compute │
        │ replaceable     │    │ replaceable     │
        │ scratch + cache │    │ transient state │
        └────────┬────────┘    └────────┬────────┘
                 │                      │
            artefacts/images       reads/writes
                 │                      │
                 ▼                      ▼
        ┌─────────────────┐    ┌─────────────────┐
        │ Registry /      │    │ Durable state   │
        │ artefact store  │    │ DB/file/object  │
        └────────┬────────┘    └────────┬────────┘
                 │                      │
                 └──────────┬───────────┘
                            ▼
                    ┌───────────────────┐
                    │ Independent       │
                    │ backup/recovery   │
                    │ domain            │
                    └───────────────────┘

 Cross-cutting: identity • secrets • networking • logs • metrics • audit
```

The boundary marked “replaceable” means **the unit can be reconstructed from known inputs without relying on undocumented state left on that unit**. It does *not* mean it can always be killed immediately. A worker processing a non-idempotent job, a server with accepted connections, or a node holding a lease may first require draining, lease expiry, checkpointing or traffic removal. Kubernetes makes the same distinction operationally: node draining evicts workloads gracefully and respects disruption controls where applicable; readiness determines whether a workload should receive traffic. citeturn499334search6turn499334search7turn499334search8

Likewise, **stateless does not mean data-free**. A stateless runtime normally means that its correctness does not depend on durable mutable state stored *locally on that runtime instance*. It may still require configuration, credentials, databases, queues, artefacts, service discovery, cached files, network identity and temporary in-flight data. Moving an application's state from `/var/lib/foo` to a remote volume changes the placement of the state; it does not by itself improve durability, backup quality or recovery behaviour.

A useful state taxonomy is the following.

| State class | Definition | Typical examples | Can local loss be tolerated? | Required treatment |
|---|---|---|---|---|
| **E — ephemeral** | Exists only for current execution and has no value after it | `/run` sockets/PIDs, temporary unpack directories, tmpfs scratch, container writable scratch | Yes, by definition | Bound size and lifetime; clear automatically |
| **R — reconstructible** | Derived from authoritative inputs; deletion costs time or bandwidth but not correctness | package caches, image pull cache, compiler cache, derived indexes, checked-out source that is also in Git | Yes, if regeneration time fits RTO | GC aggressively enough to prevent pressure; protect against cache poisoning |
| **O — operational state** | Needed to resume or coordinate operations but may not itself be business-authoritative | job queues, deployment metadata, scheduler state, checkpoints, CI history | Usually no, without service disruption or duplicate work | Explicit RPO/RTO; replicated and/or backed up according to consequence |
| **A — authoritative durable state** | The system of record whose loss changes truth | database records, canonical objects, sole copy of uploaded data, canonical artefact if not reproducible | No | Transactional durability, replication where required, independent backup and restore testing |
| **I — identity/secrets** | Credentials or cryptographic material that establish authority | private keys, signing keys, API credentials, recovery keys | Usually catastrophic or security-significant | Minimal distribution, rotation, protected backup/escrow where necessary |
| **L — logs/audit/telemetry** | Evidence about what happened | logs, traces, metrics, audit records | Depends on operational/legal need | Retention based on purpose; separate high-value audit evidence from expendable telemetry |

This classification is more useful than the binary “persistent versus ephemeral”. A 400 GiB build cache may be persistent across jobs yet entirely reconstructible. A 20 KiB signing key may occupy almost no disk but be among the most important pieces of state in the organisation.

Linux itself reinforces these distinctions. The Filesystem Hierarchy Standard places transient runtime information under `/run`, variable persistent data under `/var`, service-related data under locations such as `/var/lib`, and site-served data under `/srv`; systemd exposes analogous lifecycle-aware concepts through `RuntimeDirectory=`, `StateDirectory=`, `CacheDirectory=`, `LogsDirectory=` and `ConfigurationDirectory=`. In systemd, runtime directories can be tied to service lifetime, whereas state/cache/log directories have persistent semantics. citeturn310803search0turn310803search16turn310803search34turn417189search5

The most important architectural question for every directory, volume, queue or database is therefore:

```text
                      Is loss acceptable?
                             │
                ┌────────────┴────────────┐
               yes                        no
                │                         │
     Can it be reconstructed        Is it authoritative,
     deterministically within       recovery-critical,
     acceptable time/cost?          identity, or evidence?
          │          │                    │
         yes         no                    ▼
          │          │              durable-state class
          ▼          ▼                    │
    reconstructible  reclassify            │
       cache         as durable            ▼
          │                          define RPO/RTO
          ▼                                │
  define TTL/size limit                    ▼
          │                    choose durability mechanism
          ▼                         + independent backup
  prove deletion is safe
```

The word **prove** matters. If nobody can answer whether a directory may be deleted, that directory is not yet a cache; it is **unclassified state**.

The second critical distinction is between **failure boundaries** and **administrative boundaries**. Two containers on one kernel have separate namespaces and potentially separate cgroups, but the host kernel remains a common failure and security boundary. Two VMs on one physical hypervisor gain separate guest kernels but still share the hypervisor, physical RAM, storage paths, NICs and power. Two physical machines remove many of those common-mode failures, but an external storage array, top-of-rack switch, identity service or data centre can remain shared. OCI describes containers using namespaces, cgroups, capabilities and related Linux isolation mechanisms, while Linux namespaces explicitly virtualise selected system resources rather than creating a new kernel. citeturn993260search0turn417189search4

A productive rule is:

> **Put a boundary where independently changing lifecycle, trust, resource demand or failure consequence justifies it.**

That rule gives four strong reasons to separate components:

| Reason for separation | Example |
|---|---|
| **Lifecycle** | build workers may be destroyed daily; a database may live for years |
| **Trust** | builds of untrusted branches should not share authority with production control processes |
| **Resource profile** | compilation is bursty CPU/I/O; request-serving may require predictable latency |
| **Failure consequence** | losing a cache is inconvenient; losing authoritative database state is unacceptable |

Separation is not free. Every new VM, cluster, storage system or scheduler adds configuration, monitoring, certificates, patching, network paths and failure modes. Good architecture therefore seeks the **fewest independently managed units needed to preserve the boundaries that actually matter**, not the maximum possible number of boxes.

## Linux mechanics: from process to filesystem to isolation boundary

At the bottom of every architecture discussed here are ordinary Linux processes. systemd can supervise those processes, assign them to cgroups, create lifecycle-specific directories, apply resource limits and sandbox filesystem access. Containers add namespace and filesystem composition around processes; VMs add a separate kernel; physical machines add an independent hardware and kernel boundary.

A practical hierarchy is:

```text
Physical machine
└── Host kernel
    ├── systemd unit / cgroup
    │   └── process tree
    │
    ├── container
    │   ├── namespaces
    │   ├── cgroup
    │   ├── image layers
    │   └── writable layer / mounted volumes
    │
    └── virtual machine
        └── guest kernel
            ├── systemd
            └── processes / containers
```

**Namespaces answer “what can this process see?”** Linux provides namespace types for resources including mounts, PIDs, networking, IPC, UTS identity, users, cgroups and time. A mount namespace can present one filesystem topology to a process while another process sees another. A PID namespace can present a distinct process-number hierarchy. These abstractions are core ingredients of containers, but they do not provide a separate kernel. citeturn417189search4turn993260search0

**cgroups answer “what resource group does this process belong to, and how should the kernel account for or control it?”** cgroup v2 uses a unified hierarchy and exposes controllers for resources such as CPU, memory and I/O. CPU allocation may be weighted or capped; memory can use a pressure boundary such as `memory.high` plus a hard ceiling such as `memory.max`; block I/O may be weighted or given bandwidth/IOPS ceilings. citeturn417189search0turn417189search1turn646570view0turn646570view1turn646570view2

A subtle but important point is that **resource controls differ by resource**. cgroups can throttle CPU, memory and device I/O, but a filesystem's total bytes or inode consumption is usually constrained by filesystem or storage-level mechanisms such as project quotas, dedicated filesystems, logical volumes or separately sized virtual disks. Linux supports user/group quotas and project quotas; XFS explicitly supports project quotas for constraining groups of files independently of Unix ownership. citeturn244401search0turn244401search1

A useful illustrative systemd service might be:

```ini
[Unit]
Description=Example bounded worker
After=network-online.target

[Service]
Type=notify
ExecStart=/usr/local/bin/worker
DynamicUser=yes

RuntimeDirectory=example-worker
StateDirectory=example-worker
CacheDirectory=example-worker

PrivateTmp=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes

CPUQuota=300%
MemoryHigh=6G
MemoryMax=8G
MemorySwapMax=1G
TasksMax=2048

IOReadBandwidthMax=/dev/nvme0n1 200M
IOWriteBandwidthMax=/dev/nvme0n1 100M
IOReadIOPSMax=/dev/nvme0n1 5000
IOWriteIOPSMax=/dev/nvme0n1 3000

Restart=on-failure
```

`CPUQuota=300%` means an illustrative upper bound equivalent to roughly three fully utilised logical CPUs. `MemoryHigh=` is intended as a pressure/throttling boundary while `MemoryMax=` is the hard ceiling; systemd also exposes `MemorySwapMax=`. Device I/O limits require the correct backing device to be identified, and systemd explicitly notes limitations in automatically resolving complicated storage stacks such as some RAID/LVM arrangements, so operators must validate where the limits actually land. citeturn646570view0turn646570view1turn646570view2

`Type=notify` is useful when the application can signal `READY=1`; readiness is preferable to treating “the process exists” as proof that dependencies are usable. systemd also supports watchdog signalling for applications that participate in that protocol. Ordering and dependency are distinct concepts: for example, merely declaring a dependency does not necessarily imply start ordering unless the appropriate ordering relationship is also expressed. citeturn310803search13turn310803search3

**Filesystems and mounts establish another boundary.** A directory is merely a namespace location; a mount associates some backing filesystem or object with that location. This matters because `/var/lib/app` might be part of the root filesystem, a separate logical volume, a network filesystem, a bind-mounted directory or a container volume. The pathname alone tells you nothing about the failure domain.

For inventory work, these commands are low-risk and disproportionately useful:

```bash
# Processes and resource consumers
ps -eo pid,ppid,user,stat,etimes,rss,%cpu,%mem,cmd --sort=-rss

# systemd / cgroups
systemctl status example.service
systemctl show example.service \
  -p ControlGroup -p MemoryCurrent -p CPUUsageNSec \
  -p IOReadBytes -p IOWriteBytes
systemd-cgls
cat /sys/fs/cgroup/cgroup.controllers

# Storage topology
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
df -hT
df -ih

# Directory consumption; -x avoids descending into other filesystems
du -x --max-depth=1 /var | sort -h

# Open-but-deleted files
lsof +L1

# Observe a process's cgroup
cat /proc/1234/cgroup
```

`df -ih` is worth treating as a first-class capacity check because a filesystem can run out of inodes before it runs out of byte capacity. `lsof +L1` addresses another common surprise: under Unix unlink semantics, deleting a directory entry does not release a file's storage while a process still has the file open; the space becomes reclaimable only when the final reference is closed. `/proc/<pid>/fd` exposes a process's file descriptors and can help trace such cases. citeturn248899search30turn248899search24turn248899search13

**tmpfs is ephemeral storage, but not “free RAM”.** Linux tmpfs stores file contents in virtual memory and may use swap if available. Its size should therefore be bounded when untrusted or bursty workloads can write to it. citeturn883018search0turn883018search1

**Container images and writable layers require careful mental separation.** The OCI image model represents an image as configuration plus an ordered set of filesystem layers. Container engines normally construct a writable layer over the image's read-only layers. That writable layer follows the container's lifecycle; data that must survive should be mounted from an explicitly managed storage location rather than accidentally depending on the writable layer. citeturn993260search2turn993260search4turn993260search5

OverlayFS is a common Linux mechanism underlying this composition model: lower layers are presented together with an upper writable layer, with copy-up behaviour when lower-layer objects are modified. OverlayFS imposes requirements on the upper filesystem and should not be treated as a generic database durability abstraction. citeturn417189search2turn417189search3

A simple laboratory illustrates namespaces without requiring a container runtime:

```bash
sudo unshare --mount --pid --fork --mount-proc bash

# Inside the new namespaces:
echo $$
mount | head
ps aux

# From another terminal, inspect namespace membership:
ls -l /proc/<PID>/ns/
```

Run this only on a disposable test machine if you are experimenting with mount changes. The important lesson is conceptual: a container is not a magic object. It is processes using kernel primitives plus an image/root filesystem and runtime policy. OCI's Runtime Specification exists to standardise this execution/configuration interface. citeturn830023search6turn993260search0

The isolation choices can now be compared cleanly.

| Boundary | Kernel shared? | Typical overhead | Isolation strength | Operational complexity | Appropriate use |
|---|---:|---:|---|---|---|
| systemd services on bare host | Yes | Lowest | Process/cgroup/sandbox boundary | Lowest | Trusted workloads, small systems, predictable topology |
| containers on one host | Yes | Low | Stronger namespace/resource partitioning, still shared kernel | Low–moderate | Packaging and workload isolation |
| separate VMs | No guest kernel sharing | Moderate | Stronger OS/kernel fault boundary | Moderate | trust/lifecycle separation, heterogeneous OS/kernel needs |
| dedicated physical hosts | No | Highest fixed cost | Hardware and kernel separation | Moderate | high-noise builds, stringent trust or fault-domain needs |
| distributed cluster | Usually multiple hosts | High control-plane cost | Multiple host failure domains | Highest | scale, automated placement/failover, large workload fleets |

“VM” and “container” answer different questions. A VM is often the cleaner boundary when you need a different kernel trust/failure domain. A container is often the cleaner boundary when you need repeatable packaging and fast lifecycle while sharing a kernel. Neither inherently protects data.

## State, storage and database durability

Storage design becomes much easier once four concepts are kept separate:

```text
        API semantics             Placement              Durability mechanism
   ┌────────────────────┐    ┌───────────────────┐    ┌───────────────────────┐
   │ block/file/object  │    │ local / network   │    │ RAID / replication    │
   │                    │    │ distributed       │    │ snapshot / backup     │
   └────────────────────┘    └───────────────────┘    └───────────────────────┘
```

**Block storage** presents addressable blocks to a host; a filesystem or database normally sits above it. **File storage** presents files and directories with protocol/filesystem semantics. **Object storage** presents named objects through an object API and is generally suited to immutable or append-oriented artefacts, backups, media and large blobs rather than pretending to be a POSIX block device. NIST SP 800-209 explicitly addresses block, file and object storage security as distinct storage technologies. citeturn961535search1

Placement adds another dimension:

| Placement | Advantage | Cost / failure implication |
|---|---|---|
| local disk | low latency, simple failure path, high locality | compute and data fate are coupled unless replicated/backed up elsewhere |
| network block | compute can be replaced independently of backing storage | network/storage service becomes dependency; latency and failover semantics matter |
| network file | shared namespace can simplify multi-node access | locking, cache consistency and failure semantics depend on protocol/server |
| distributed storage | can survive individual device/node failures | quorum, repair traffic, placement, network partitions and operational complexity |
| managed database/storage service | delegates much of hardware/control-plane operation | provider dependence, egress/cost, service limits, region/control-plane failure modes |

A database cares about far more than “there is a filesystem”. PostgreSQL's durability model depends on WAL and the storage stack correctly honouring flush/synchronisation operations. PostgreSQL 19's current reliability documentation emphasises that reliable commits ultimately rely on nonvolatile storage honouring the operating system's persistence requests; its `fsync` setting controls whether PostgreSQL attempts to ensure updates are physically written before reporting durable completion. Disabling `fsync` can risk corruption after crashes, whereas asynchronous commit is a narrower trade-off that can lose recent acknowledged transactions without deliberately disabling WAL consistency machinery. citeturn571550search0turn571550search1

SQLite provides an excellent counterexample to “a shared filesystem solves state”. SQLite's WAL documentation states that WAL mode requires all processes to be on the same host because its shared-memory coordination does not work over a network filesystem. That does not mean every SQLite deployment is unsafe; it means storage semantics must match the database's documented expectations rather than being inferred from the fact that both expose “files”. citeturn571550search5turn571550search6

For replicated databases, another distinction matters: **replication is not backup**. PostgreSQL's streaming replication is asynchronous by default, meaning a failover can lose transactions that had not yet reached the standby. Synchronous modes trade additional commit dependency/latency for stronger acknowledgement guarantees. PostgreSQL documentation also treats failover as a separate operational concern rather than assuming a standby automatically solves every HA problem. citeturn798219search0turn798219search1turn798219search9

The following four mechanisms solve different problems:

| Mechanism | Primary purpose | Survives disk failure? | Survives accidental deletion? | Survives site loss? | Historic recovery points? |
|---|---|---:|---:|---:|---:|
| RAID/mirroring | local device availability | often, within redundancy tolerance | No; deletion is mirrored | No | No |
| replication | service/data availability across replicas | usually | Usually **not** if deletion/corruption replicates | only if replicas cross sites and design supports it | Usually no |
| snapshot | rapid point-in-time rollback/copy | depends on snapshot placement | Yes, if retained before deletion | only if copied to independent site | Yes |
| independent backup | recovery from loss/corruption/disaster | Yes, if independent | Yes | Yes, if offsite | Yes, according to retention |

Linux MD documentation describes software RAID as a mechanism for combining devices with redundancy/layout semantics; NIST storage-security guidance separately discusses replication, backup, retention, protection and recovery. Treating RAID as backup collapses two distinct failure models into one. citeturn961535search3turn961535search1

**Snapshots are particularly easy to over-credit.** A snapshot on the same storage appliance, under the same administrative credentials and in the same site, may be an excellent fast rollback mechanism while still being a poor defence against appliance failure, destructive compromise or site loss. The stronger architecture is layered:

```text
primary data
    │
    ├── synchronous/async replica       ← availability
    │
    ├── local snapshots                 ← fast rollback
    │
    └── independent backup repository   ← recovery
                │
                └── off-site/off-domain copy
```

For highly available storage, the hardest problem is often not copying bytes but determining **who is allowed to write** after a partition. A distributed system that permits two isolated writers to believe they are primary can produce split brain. Quorum-based systems such as etcd require a majority to make progress, which prevents two minority partitions from independently committing state; systems that share a writeable resource commonly use fencing so that the losing node cannot continue modifying it. citeturn798219search15turn798219search36

That gives a practical storage decision tree:

```text
Does the application need durable mutable state?
 │
 ├─ no ──► local ephemeral/reconstructible storage may be sufficient
 │
 └─ yes
     │
     ├─ Can the application use object semantics?
     │      └─ yes ─► object store is often the simplest decoupling
     │
     └─ Does it need filesystem/block/database semantics?
            │
            ├─ single writer acceptable?
            │     └─ local or network block + validated recovery/failover
            │
            └─ multiple active writers?
                  └─ use application/storage design explicitly built
                     for concurrent/distributed coordination
```

A database volume should therefore have a **durability contract**, not merely a mount point. A useful contract records: owner, source of truth, consistency model, acknowledgement semantics, expected write latency, replication mode, RPO, RTO, snapshot procedure, backup location, restoration procedure and failover/fencing behaviour.

RPO and RTO should be numerical. Suppose a service produces an illustrative **20 MB/s of authoritative writes** and its recovery point objective is 15 minutes. If protection consists solely of periodic copies and the last successful recovery point can lag by the full interval, 15 minutes exposes roughly:

\[
20\ \mathrm{MB/s}\times 900\ \mathrm{s}=18{,}000\ \mathrm{MB}\approx18\ \mathrm{GB}
\]

of changes to the target RPO. That calculation says nothing about acceptable risk; it simply makes the implied data-loss envelope visible. A log-shipping or continuous-WAL design may reduce the recovery-point interval substantially compared with periodic full copies. PostgreSQL's WAL/backup tooling also provides `pg_verifybackup`; importantly, PostgreSQL's own documentation warns that verification cannot substitute for actually testing restores. citeturn571550search3

**Backups should therefore be judged by restored output, not by successful copy jobs.** A defensible acceptance test is: restore into a clean environment, replay required logs/WAL, start the service, run integrity checks and application-level queries, then record the last recoverable timestamp and elapsed recovery time. Those measured figures are the observed RPO and RTO for that drill.

The same principle applies to credentials. A replicated secret-store service whose recovery root key exists only inside the same infrastructure may be highly available day-to-day and unrecoverable after a catastrophic loss. Identity bootstrap should therefore have an intentionally small root of trust outside the systems that depend on it.

## Build systems, runtime compute and resource contention

A healthy build architecture separates **control**, **execution**, **artefacts** and **cache**:

```text
             commit / build request
                     │
                     ▼
             ┌──────────────┐
             │ CI control   │
             │ queue/state  │
             └──────┬───────┘
                    │ admitted job
           ┌────────┴─────────┐
           ▼                  ▼
    ┌─────────────┐    ┌─────────────┐
    │ worker A    │    │ worker B    │
    │ scratch     │    │ scratch     │
    │ local cache │    │ local cache │
    └──────┬──────┘    └──────┬──────┘
           │                   │
           └─────────┬─────────┘
                     ▼
            ┌────────────────┐
            │ Registry /     │
            │ artefact store │
            └────────────────┘
```

The **controller** normally owns or depends on operational state: queue state, workflow definitions, worker registration, result metadata and possibly logs. The **worker** should ideally own no irreplaceable state. This distinction is visible in production systems beyond any one CI product: GitHub explicitly recommends ephemeral self-hosted runners for autoscaling models, where a runner can be deregistered after processing a job, and warns that runner logs must be forwarded externally if the runner itself disappears. citeturn666710search0

A replaceable worker needs four properties:

1. everything needed to create it is known;
2. authoritative inputs live elsewhere;
3. outputs that matter are committed elsewhere before the job is considered complete;
4. incomplete execution can be safely retried, resumed or detected.

That final point is why **replaceable is not the same as disposable**. If a job has already published half of a multi-step change, blindly killing it may leave external systems inconsistent. The architectural remedies are idempotency, transactional publication, leases, checkpointing or explicit drain protocols.

Build reproducibility is a related but different property. The Reproducible Builds project defines a reproducible build as one where the same source, build environment and instructions produce bit-for-bit identical artefacts. `SOURCE_DATE_EPOCH` is one common mechanism for normalising embedded timestamps. A hermetic build goes further by controlling undeclared environmental inputs such as host packages, network fetches and ambient files. citeturn108920search12turn108920search8

The stronger the build is at controlling its inputs, the easier it becomes to make builders disposable because hidden local machine state no longer participates in correctness.

**Caches require their own trust model.** BuildKit supports local and remote cache import/export mechanisms and reports its local cache through commands such as `buildctl du -v`. Its project documentation explicitly treats untrusted cache imports as a security concern because manipulated cache metadata can create incorrect cache matches; SLSA similarly discusses build-cache poisoning and recommends tying trusted cache results to the relevant inputs or trusted provenance. citeturn108920search0turn108920search13turn108920search44

Therefore:

```text
authoritative source  ────────────────┐
locked dependencies  ────────────────┤
declared toolchain    ────────────────┼──► build correctness
trusted provenance    ────────────────┘
          ▲
          │
      cache may accelerate this path
      but must not silently redefine it
```

Remote builders are useful when compilation needs high CPU, memory or specialised architecture while the control system should remain small and stable. BuildKit supports a remote driver and multiple cache backends, making that separation technically straightforward; the harder problem is policy around admission, identity and cache trust. citeturn108920search38turn108920search0

**Resource contention is where logical separation often becomes economically justified.** Consider an illustrative 16-vCPU, 32-GiB host:

| Demand | CPU | RAM |
|---|---:|---:|
| production runtime at busy percentile | 7 vCPU | 12 GiB |
| one build | 8 vCPU | 10 GiB |
| two simultaneous builds | 16 vCPU | 20 GiB |
| total with two builds | **23 vCPU** | **32 GiB** |

Two builds create a CPU demand of \(23/16=144\%\) of physical capacity and leave effectively no RAM headroom before accounting for the kernel, filesystem cache, hypervisor or spikes. Limiting a worker to one build and six CPU-equivalents changes the illustrative CPU demand to \(7+6=13\) vCPU, or about 81% of capacity. But that still says nothing about storage latency: an unconstrained build doing thousands of metadata operations and random writes may degrade a latency-sensitive database while consuming only modest CPU.

This is why **concurrency limits and kernel resource limits solve different problems**:

```text
job admission:
    "Should another build start?"

CPU/memory cgroups:
    "How much compute may this workload consume?"

I/O limits:
    "How much pressure may it put on this device?"

filesystem quota:
    "How many bytes/inodes may it own?"

security boundary:
    "What may it access even if compromised?"
```

A concurrency setting in one runner controls only jobs that pass through that runner. It cannot constrain another runner, an administrator running a build directly, another daemon using the same BuildKit service or an unrelated process. The robust design therefore enforces limits at **both admission and resource boundaries**.

cgroup v2 and systemd provide CPU weights/quotas, memory pressure and hard limits, task count controls and block-I/O bandwidth/IOPS controls. Filesystem/project quotas provide hard storage ownership limits separately. citeturn417189search0turn646570view0turn646570view1turn646570view3turn244401search0

A reasonable admission equation for a homogeneous worker pool is:

\[
N_\text{jobs}
\le
\min\left(
\left\lfloor\frac{C_\text{available}}{C_\text{job}}\right\rfloor,
\left\lfloor\frac{M_\text{available}}{M_\text{job}}\right\rfloor,
\left\lfloor\frac{I_\text{safe}}{I_\text{job}}\right\rfloor
\right)
\]

where CPU, memory and I/O budgets are measured at a high percentile rather than from averages. A scheduler that only considers CPU cores while disk saturation determines latency is doing incomplete admission control.

Headroom should be derived from workload variance and recovery obligations. If a service must survive one node loss, a four-node pool running each node at 90% leaves only 40 percentage points of total spare capacity; losing one node removes 25% of total capacity and pushes the survivors beyond nominal capacity. At 70% steady-state utilisation, losing one of four equal nodes produces approximately:

\[
\frac{4\times0.70}{3}=0.933
\]

or 93.3% utilisation on the remaining three before any surge. This simple N-1 arithmetic is often more useful than a generic instruction to “keep 20% free”.

Google SRE's production guidance similarly treats capacity planning, overload behaviour, load shedding, failure testing and spare capacity as launch concerns rather than afterthoughts. citeturn666710search2turn666710search3turn666710search4

Build and runtime separation becomes compelling before a fleet becomes “large” when any of these conditions occurs: build bursts violate runtime latency objectives; build inputs are less trusted than runtime code; builders need substantially different patch/reboot cadence; build disk churn creates storage pressure; build jobs require privileged host access; or replacing build workers needs to be independent from serving traffic.

A documented production example is Netflix's “bakery” model, in which image baking is performed as a separate process and the resulting machine image becomes a deployable artefact. The useful general lesson is not Netflix's particular tooling; it is the separation between **build work** and **runtime instance lifecycle**, coupled with immutable deployment artefacts. citeturn666710search8

At much larger scale, Meta's published infrastructure describes schedulers coordinating very large container fleets and explicitly accounting for failure domains and lifecycle. That scale should not be copied as a topology prescription for a small environment; it is useful evidence that once workload count becomes enormous, placement and lifecycle coordination become control-plane problems in their own right. citeturn666710search7turn666710search6

## Lifecycle, garbage collection and proving replaceability

Infrastructure is only genuinely replaceable if replacement has been exercised. The complete lifecycle is:

```text
base OS/image
    │
    ▼
provisioning
    │
    ▼
machine identity bootstrap
    │
    ▼
configuration + secrets
    │
    ▼
join control plane / service discovery
    │
    ▼
readiness checks
    │
    ▼
real canary workload
    │
    ▼
admit production traffic/jobs
    │
    ▼
steady state
    │
    ▼
remove from admission / drain
    │
    ▼
finish, hand off or checkpoint in-flight work
    │
    ▼
destroy local ephemeral/reconstructible state
    │
    ▼
replace instance
```

The architecture is deficient if any arrow depends on undocumented manual state from the old machine.

**Provisioning should establish mechanics; configuration should establish intent.** A practical arrangement is an immutable or tightly controlled base image plus configuration-as-code describing services, mounts, packages or containers. The exact tool matters less than whether the output is repeatable and reviewable.

The bootstrap chain deserves explicit design because circular dependencies are common:

```text
BAD
runtime needs secrets
    └── secret service runs only on runtime
            └── secret service needs registry
                    └── registry auth needs secrets

BETTER
minimal machine identity / root of trust
    │
    ├── retrieve secrets
    ├── retrieve desired configuration
    ├── authenticate to registry/control plane
    └── start higher-level services
```

The minimum bootstrap root should be deliberately small enough to recover when higher-level control planes are unavailable.

**Readiness should test usefulness rather than existence.** A process that has opened its PID but cannot authenticate to its database is alive but not ready. systemd's notification protocol and Kubernetes readiness probes both embody this distinction in different environments. citeturn310803search13turn499334search8

A canary should exercise a meaningful path: for a build worker, perform an actual build, upload its artefact and verify its digest; for a runtime, make an authenticated request that reaches required dependencies. Google SRE explicitly recommends canarying and staged rollouts as reliability practices. citeturn666710search5turn666710search2

**Draining is the inverse of readiness.** Stop assigning new work, allow existing work to finish or checkpoint, then remove the machine. Kubernetes' `drain` command is a concrete orchestration example of this pattern: workloads are evicted and graceful termination/disruption controls are taken into account before a node is considered ready for maintenance. citeturn499334search6

A useful **deletion contract** for every local state category looks like this:

| Field | Example for build cache |
|---|---|
| Owner | build platform |
| Path/store | worker cache directory |
| State class | reconstructible |
| Authoritative source | source repo + locked dependencies + build definition |
| Maximum age | illustrative 14 days |
| Soft pressure threshold | illustrative 70% filesystem use |
| Emergency threshold | illustrative 85% |
| Active-use check | ensure no running job references entry |
| GC action | cache-aware prune, oldest/least useful first |
| Recovery | rebuild from canonical source |
| Proof of safety | clean worker produces valid equivalent artefact |
| Exception | pinned toolchain layer required for incident recovery |

The important property is not the particular 14-day number; it is that **expiry is justified by measured reuse value and regeneration cost**.

BuildKit provides configurable garbage collection including concepts such as reserved space, maximum used space and minimum free space. Its GC policy is preferable to deleting arbitrary storage paths because the builder understands its cache graph. citeturn993260search8turn108920search31

Before pruning, inspect:

```bash
buildctl du -v
```

On an isolated test worker, an operator can then exercise the documented `buildctl prune` path and observe whether the subsequent clean build succeeds. BuildKit's README documents both disk-usage inspection and prune operations. citeturn108920search0

For generic disk pressure, the operating rule should combine **capacity**, **inodes**, **write rate** and **time to exhaustion**:

\[
T_\text{full}
=
\frac{\text{free bytes}}
{\text{net allocation rate}}
\]

If a worker has 100 GiB free and net consumption is 20 GiB/hour, a static “80% full” alert hides the more useful fact that exhaustion is roughly five hours away. Conversely, 90% usage on a stable, deliberately fixed-size archival filesystem may be benign.

Illustrative worker thresholds might be:

| Signal | Illustrative action |
|---|---|
| <60–70% bytes/inodes | normal cache retention |
| 70–80% | background GC |
| 80–90% | aggressive reconstructible-state GC; reduce admissions |
| >90% or projected exhaustion within one job duration | stop admitting disk-heavy jobs |
| inode exhaustion approaching before byte exhaustion | clean small-file caches / redesign layout |

These are deliberately **illustrative**, not universal. A database filesystem should not use the same emergency deletion policy as a build cache.

Thin provisioning introduces another layer. Deleting files inside a guest does not necessarily return physical extents to a thin pool unless discard/TRIM traverses the stack. Linux's `fstrim` reports and discards unused blocks where the underlying stack supports it, and the manual notes that periodic trimming is generally preferable to excessively frequent trimming for many systems. LVM thin provisioning can reclaim space through discard where correctly configured. citeturn248899search0turn248899search12turn248899search1

A validation sequence is therefore:

```bash
# Inside the filesystem:
df -hT
df -ih
du -xsh /path/to/cache

# Detect still-open deleted objects:
lsof +L1

# If the stack supports discard and policy permits:
sudo fstrim -av

# Then inspect the underlying thin pool / host allocation
# with the storage platform's native tooling.
```

A drop in `du` is not proof that thin-pool physical allocation dropped. A drop in thin allocation is not proof that an external storage provider bills less. Validate each layer independently.

**Rotation schedules should be consequence-driven rather than ritual-driven.**

| Item | Better trigger | Illustrative range |
|---|---|---|
| untrusted build worker | after job, threat boundary breach, or dirty-state detection | every job for high-risk workloads; daily/weekly for lower-risk trusted fleets |
| base worker image | patch SLA or image drift | days to a month depending on exposure |
| runtime node | base-image patch, kernel update, drift, capacity rebalancing | regular rolling replacement, often weeks rather than years |
| build cache | pressure + cache hit/value decay | hours to weeks depending on reuse |
| snapshots | RPO and recovery workflow | minutes to hours for high-value mutable state |
| independent backups | measured RPO and change rate | continuous log/WAL plus periodic base copies, or daily/weekly where appropriate |
| restore drills | consequence of failure and change rate of recovery path | monthly for highly critical state; quarterly may be sufficient for lower tiers |
| TRIM | storage characteristics | commonly periodic rather than per-delete |

NIST SP 800-209's 2020 final publication discusses backup planning, retention, protection and recovery testing. A Revision 1 Initial Public Draft was published on 22 July 2026 and, as of 26 November 2026, is still a draft rather than the final replacement, so production policy should not silently treat that draft as normative final guidance. citeturn961535search1turn961535search0

A useful patch rule is similarly based on exposure rather than calendar aesthetics: critical remotely exploitable vulnerabilities on internet-facing systems may justify an illustrative 24–72-hour remediation objective; less exposed high-severity issues might use 7–14 days; routine image refresh can be monthly. Those figures are examples of policy bands, not standards. The more robust metric is **maximum known-vulnerability exposure time versus service risk**.

A worker is proven replaceable only after this drill succeeds:

```text
1. record active jobs and cache size
2. drain the worker
3. destroy it
4. provision a clean replacement
5. obtain identity and configuration automatically
6. join the worker pool
7. execute a representative clean build
8. publish artefact
9. validate artefact/digest/function
10. verify no required data had to be copied from the destroyed worker
```

A runtime is proven replaceable by the analogous test: remove one instance or node, recreate it from declared configuration, attach only intentional external state, bring it to readiness and demonstrate application correctness and RTO. Until that test has happened, “immutable infrastructure” is an aspiration rather than an observed property.

## Choosing granularity and orchestration by scale

There is no workload-count threshold at which Kubernetes suddenly becomes correct. The economic value of orchestration arises when **automated placement, rollouts, rescheduling, quotas, service discovery and failure-domain management save more operational work than the platform itself consumes**.

Four reference scales make the trade-off clearer. The numbers below are **illustrative assumptions**, not industry thresholds.

| Scale | Illustrative environment | Likely pain point | Sensible default |
|---|---|---|---|
| one server | 8–32 cores, 32–128 GiB RAM, 10–40 long-lived services, 1–2 builds | contention and accidental state coupling | systemd or containers; perhaps separate VMs for lifecycle/trust |
| small fleet | 3–10 servers, 20–200 workloads, 2–10 concurrent builds | manual placement and host failure | VM + containers/Compose or a simple scheduler; separate build pool |
| medium fleet | 10–100 nodes, 100–2,000 workloads, 10–100 builds | scheduling, rollouts, quotas and failure-domain coordination | scheduler/orchestrator increasingly valuable |
| large fleet | 100+ nodes, thousands of workloads, 100+ concurrent builds | distributed control, fleet automation, multi-failure recovery | mature orchestration and distributed control plane become hard to avoid |

The break-even point moves dramatically with team size and workload heterogeneity. Ten nearly identical servers can be easier to operate than three servers running dozens of unrelated, independently deployed systems.

**Systemd/bare Linux** has the strongest simplicity argument. It uses the host's native service manager, cgroups, filesystem paths and journal without introducing a distributed control plane. It is an excellent choice where placement is static and failover can be engineered explicitly. Its weakness is fleet-level coordination: it does not by itself become a cluster scheduler. systemd's resource-control and service lifecycle facilities are already sophisticated enough for many single-host and small-fleet applications. citeturn310803search4turn417189search5

**VMs plus containers/Compose** add a valuable kernel/lifecycle boundary while keeping service definitions relatively understandable. A common pattern is one VM for runtime services, another for builds, another for databases/control systems, each running containers. The major hidden assumption is that VMs on one physical host are not independent hardware failure domains. Their separation is still useful for patching, security and resource accounting, but a motherboard, hypervisor or storage-controller failure can remove all of them simultaneously.

**A simpler scheduler** can be appropriate when dynamic placement and batch scheduling matter but a Kubernetes-sized API and ecosystem are unnecessary. Nomad is one documented example: its architecture separates server/control roles from clients executing workloads, and its production reference architecture describes multiple servers for control-plane availability. The lesson is generic: as soon as scheduling is distributed, one has acquired consensus/control-plane operations even if the scheduler is deliberately simpler than Kubernetes. citeturn433296search0turn433296search2turn433296search4

**Kubernetes** formalises the control-plane/worker-node split, declarative workload state, resource requests/limits, probes, storage objects and node lifecycle. Current Kubernetes documentation describes the control-plane components separately from worker nodes; Persistent Volumes decouple storage resources from Pod lifecycles; resource requests and limits influence scheduling and enforcement; draining provides a coordinated node-maintenance path. citeturn433296search1turn499334search0turn499334search4turn499334search6

Its strengths are substantial when those abstractions are needed. Its cost is equally real: control-plane availability, certificate lifecycle, network policy, storage integration, upgrade compatibility, observability, admission policy and cluster recovery are new operating concerns. Kubernetes should be adopted because its automation removes larger operational problems, not because containers exist.

A particularly effective **hybrid** is often:

```text
┌───────────────────────────────────────────────┐
│ durable / conservative lifecycle             │
│ databases • identity • core registry         │
│ dedicated VMs, hosts, or managed services    │
└───────────────────────┬───────────────────────┘
                        │
                        ▼
┌───────────────────────────────────────────────┐
│ scheduled replaceable compute                │
│ stateless runtimes • build workers • batch   │
│ simple scheduler or Kubernetes               │
└───────────────────────────────────────────────┘
```

This keeps complex persistent systems from being moved into an orchestrator merely for architectural symmetry, while still obtaining dynamic scheduling where it has high leverage.

Kubernetes itself does not make storage safe. Persistent Volume reclaim policy may be `Retain` or `Delete`, and dynamically provisioned storage classes commonly have deletion-oriented defaults unless configured otherwise. Access modes describe attachment/access capabilities but should not be mistaken for a complete data-consistency protocol. citeturn499334search0turn499334search1

A useful separation economics test is to score a candidate boundary along five axes:

| Question | 0 | 1 | 2 |
|---|---:|---:|---:|
| different lifecycle? | same | somewhat | radically different |
| different trust level? | same | constrained | untrusted vs privileged |
| resource interference? | negligible | occasional | SLO-impacting |
| failure blast radius? | harmless | inconvenient | major outage/data risk |
| independent scaling? | never | sometimes | frequent |

A score around 0–3 rarely justifies a new physical platform. Around 4–6, a VM/cgroup/container boundary often pays off. Around 7–10, a separate host/pool/control domain deserves serious consideration. This scoring system is an **inference and decision aid**, not an industry standard.

Consider one-server economics. If a 16-core server serves production at 7 cores most of the day and builds consume 8 cores for four hours per day, buying a separate build server leaves hardware idle much of the time. Colocation is economically rational *if* CPU/I/O isolation and security can contain the build burst. If p99 runtime latency doubles every time builds run, the saved machine cost is being paid as application instability. Separation begins paying for itself when the cost of degraded SLO, operator work or security exposure exceeds the fixed cost of another failure domain.

At small-fleet scale, separation frequently pays before orchestration does: a dedicated worker VM/host pool plus stable runtime VMs can remove most build interference without introducing a cluster control plane.

At medium scale, manual placement becomes a hidden labour tax. If 40 nodes each require just 15 minutes per week of manual workload balancing, maintenance exceptions or bespoke rollout handling, that is ten staff-hours weekly before incident cost. A scheduler that eliminates most of it may justify its control-plane overhead.

At large scale, the arithmetic shifts again. With hundreds of hosts and thousands of independently changing workloads, repeatable scheduling, rollouts, quota enforcement and fault-domain awareness cease to be convenience features. Meta's large-scale scheduler publications provide a real-world example of this transition, although their exact architecture should not be projected downwards onto a small fleet. citeturn666710search7turn666710search6

Failure domains should also drive capacity planning. Suppose a service needs 80 units of compute and runs across four equal hosts. If N+1 is required, total usable cluster capacity must remain at least 80 after one host disappears. Each host can therefore contribute at most:

\[
\frac{80}{3}\approx26.7
\]

units after failover, implying installed four-host capacity of at least \(4\times26.7\approx106.7\) units before extra burst margin. The “unused” 26.7 units are not waste; they are purchased recovery capacity.

For data systems, scale is instead often bounded by **latency, write amplification, working set and recovery time** rather than workload count. A 3-TB database may justify isolated storage and sophisticated backup with one application; 500 tiny stateless services may be happy on a simple container platform.

## Failure drills, recovery criteria and standards

Infrastructure claims become trustworthy only when turned into observable failure experiments. The following drills are vendor-neutral and deliberately cover compute, state, control plane and recovery.

| Drill | Expected symptoms | Correct containment/recovery | Observable pass criterion |
|---|---|---|---|
| **Build worker disk disappears** | worker fails; local cache/checkouts vanish | remove worker from admission, replace from image/config, rerun job | no authoritative data lost; clean build publishes valid artefact within worker RTO |
| **Runtime VM disappears** | connections to that instance fail | routing removes instance; replacement starts and reconnects to external state | service returns within RTO; application integrity checks pass |
| **Entire physical host fails** | all VMs/containers on host vanish simultaneously | reschedule/recover on another physical failure domain | recovery does not depend on disk attached only to dead host |
| **Network path to storage fails** | I/O stalls/errors; database may fence or stop | fail closed or move ownership according to documented protocol | no simultaneous uncoordinated writers; consistency check passes |
| **Backup destination fills** | backup jobs fail or retention cannot advance | alert before recovery window is lost; add capacity/expire according to policy | at least required recovery points remain restorable |
| **Credential expires** | authentication errors; readiness fails | rotate credential through identity process without copying ad-hoc secrets | replacement obtains valid identity automatically and audit trail records rotation |
| **Database crashes during commit** | abrupt restart; WAL recovery | database follows documented recovery path | committed transactions satisfy configured durability contract; integrity checks pass |
| **Checkpoint interrupted** | partial checkpoint/output | ignore incomplete checkpoint; resume from last committed one | no duplicate externally visible output; progress resumes within RTO |
| **Registry unavailable** | new pulls/deployments/build publications fail; already-running processes may continue | freeze changes, use validated mirror/cache if designed, restore registry | running service remains stable; new deployment succeeds after registry recovery |
| **CI/control plane fails** | no new scheduling, queue/API unavailable | preserve workers/runtimes where appropriate; restore controller state | controller resumes without corrupt queue state or duplicate irreversible jobs |
| **Simultaneous CPU/I/O overload** | queue depth rises; latency/IO wait increase | admission control rejects/delays builds; protect runtime resources | application p99/error target remains inside defined emergency SLO |
| **Incomplete log restore** | service data recovers but historical evidence is missing | classify gap explicitly; recover separate log backup if required | recovery is rejected if required retention cannot be demonstrated |
| **Accidental cache GC** | cold builds, cache misses | regenerate from authoritative inputs | successful clean rebuild proves cache was non-authoritative |
| **Accidental durable-state deletion** | service-level data missing | recover snapshot/independent backup to target point | measured restored timestamp satisfies RPO and restoration time satisfies RTO |
| **Split-brain simulation** | isolated nodes each attempt ownership | quorum/fencing denies at least one writer | only one writer can mutate authoritative state |
| **Inode exhaustion** | writes fail despite free GiB | clear classified small-file cache or increase capacity | `df -ih` returns below threshold and affected service resumes safely |

PostgreSQL's WAL and backup tooling provide concrete database mechanisms for several of these drills, while quorum systems such as etcd and fencing systems such as Pacemaker illustrate the split-brain class. citeturn571550search0turn571550search3turn798219search15turn798219search36

Recovery criteria should be application-level wherever possible. “VM powered on” is not recovery. “Database process started” is not recovery. Better evidence is: the application can read and write a known test record, the recovered database reaches the expected transaction point, an artefact digest matches, the queue contains the expected number of jobs, the RPO is measured from the last known committed event, and the observed recovery duration falls inside the RTO.

Google's SRE launch guidance explicitly includes repeatable builds, machine/rack/data-centre failure considerations, backup/restore and staged rollout concerns, making failure testing part of production readiness rather than solely disaster recovery. citeturn666710search2

The standards landscape should be read with similar precision.

**ISO/IEC 27001:2022** is the current third edition of the requirements standard for information security management systems, published in October 2022, with Amendment 1:2024. It establishes ISMS requirements; it does not prescribe Docker, Kubernetes, particular storage media or a topology. Its full normative text is commercially licensed, so this report only relies on ISO's public metadata/abstract and does not invent clause text or control numbers. Certification requires an assessment against the standard; following individual technical practices does not itself amount to certification. citeturn210180search0

**ISO/IEC 27002:2022**, third edition, provides guidance on information-security controls. It is guidance supporting control selection and implementation, not a container-orchestration architecture specification. Again, only the public ISO description can be verified here without the licensed full text. citeturn210180search1

**ISO/IEC 27040:2024**, second edition, is specifically concerned with storage security and is more directly relevant to storage design, protection and management. ISO's public page confirms the 2024 edition and scope, but the paid normative text should be consulted for any formal compliance mapping. citeturn210180search2

**ISO 22301:2019**, second edition, covers business-continuity management-system requirements and therefore provides a management context for recovery objectives, continuity and exercises. Amendment 1:2024 exists, but ISO 22301 should not be presented as prescribing a particular Linux HA or backup implementation. citeturn210180search4turn210180search3

**NIST SP 800-190**, finalised in September 2017, remains a useful container-security guide covering risks around images, registries, orchestrators, containers and hosts. It is older than many present-day platform implementations, so its architectural threat model is more durable than its product-era details. citeturn830023search0

**NIST SP 800-209**, final 2020, deals directly with storage infrastructure security, including storage technologies, backup and recovery concerns. Its Revision 1 Initial Public Draft was issued in July 2026 but is not, as of 26 November 2026, the final revision. citeturn961535search1turn961535search0

**CNCF's Cloud Native Security Whitepaper v2** is community guidance rather than a normative standard. Its value here is the separation of supply-chain, runtime, infrastructure and control-plane concerns; it should not be confused with certification requirements. citeturn830023search1turn830023search2

Kubernetes' own Security Checklist likewise encourages separation of sensitive workloads and appropriate controls, but it is product guidance, not an ISO/NIST compliance definition. citeturn830023search3

The larger lesson is that standards mostly demand or encourage **risk management, control, recovery capability and evidence** at a higher level than “use technology X”. Good Linux architecture can support those objectives; technology choice alone cannot demonstrate them.

## Practical field guide, anti-patterns, glossary and reading path

A useful practical lab starts with **state discovery** rather than architecture drawing. On a disposable or non-production Linux machine, inventory mounts, directories, processes and resource groups:

```bash
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
df -hT
df -ih

systemctl list-units --type=service --state=running
systemd-cgls

sudo du -x --max-depth=1 /var 2>/dev/null | sort -n
sudo lsof +L1
```

Then create a table for every substantial write path:

```text
/path
owner
writer process
state class E/R/O/A/I/L
source of truth
rebuild time
max acceptable loss
max acceptable outage
backup target
retention
safe deletion procedure
how deletion is validated
```

Anything without an owner or source-of-truth answer is a design finding.

A second lab tests filesystem versus lifecycle state using systemd:

```ini
[Service]
ExecStart=/usr/local/bin/demo
RuntimeDirectory=demo
StateDirectory=demo
CacheDirectory=demo
```

Observe the resulting directories and service lifecycle. The conceptual point is to make **intent visible in configuration** instead of storing runtime sockets, persistent records and caches in one undifferentiated path. systemd explicitly distinguishes these directory classes. citeturn417189search5

A third lab creates a disposable namespace:

```bash
sudo unshare --mount --pid --fork --mount-proc bash
mount -t tmpfs -o size=128M tmpfs /mnt
dd if=/dev/zero of=/mnt/test bs=1M count=32
df -h /mnt
exit
```

This demonstrates that a mount can be transient and namespace-specific. tmpfs itself is backed by virtual memory and may consume swap, so the size limit remains operationally meaningful. citeturn883018search0

A fourth lab validates backup rather than merely creating one. Take a small test database, create records with known IDs and timestamps, execute the documented backup path, destroy the test instance, restore into a blank instance, verify the record set and record elapsed time. PostgreSQL's `pg_verifybackup` can validate backup structure and manifest consistency, but its documentation still emphasises that test restoration remains necessary. citeturn571550search3

A fifth lab tests replacement: provision two identical workers, run the same representative build on a warm worker and a clean worker, then compare outputs and timings. If the clean worker cannot build without copying an undocumented directory from the old worker, hidden state has been discovered.

The most common anti-patterns are architectural category errors rather than bad products:

| Anti-pattern | Why it fails | Better model |
|---|---|---|
| “It is in a volume, therefore safe” | volume may share host/device/failure domain and have no backup | define durability and recovery contract |
| “It is replicated, therefore backed up” | deletion/corruption may replicate immediately | independent retained recovery points |
| “The container is stateless” while critical files live in writable layer | container lifecycle destroys hidden state | explicit external durable mount or truly reconstructible data |
| “The worker is ephemeral” but contains unique experiments/checkouts | declaration disagrees with reality | classify and publish authoritative work before deletion |
| one concurrency knob as resource isolation | bypass paths remain; I/O and memory may still saturate | admission + cgroup + quota + security controls |
| separate VMs on one host called “HA” | physical host remains common failure domain | model actual fault boundaries |
| network filesystem used for any database because it is “shared” | DB locking/fsync semantics may not match | validate database-supported storage semantics |
| snapshots called backups | same-array/site/admin loss may remove both | independent backup domain |
| cache deletion with `rm -rf` and no ownership graph | may remove active or misclassified state | cache-aware GC + deletion contract |
| immutable image with mutable undocumented boot scripts | rebuild depends on hidden external state | declarative bootstrap and canary |
| orchestration adopted to “fix reliability” | control-plane/storage/network complexity increases | adopt when specific automation benefits dominate |
| backup success treated as recovery success | unreadable/incomplete copy may remain undetected | periodic clean-room restore test |

SQLite WAL's network-filesystem restriction and Kubernetes' explicit PV lifecycle semantics illustrate why storage abstractions must be checked against the application's actual guarantees rather than inferred from names such as “volume”. citeturn571550search5turn499334search0

**Glossary.** An *authoritative state* is the canonical representation of truth. A *cache* is reconstructible acceleration data. A *checkpoint* is a committed recovery point for incomplete work. A *control plane* decides desired state, scheduling or orchestration; a *data plane* performs the useful work or stores application data. A *failure domain* is a set of components that can fail from one cause. *RPO* is the maximum acceptable age of recoverable data after a failure; *RTO* is the targeted time to restore service. *Fencing* prevents a node that has lost ownership from continuing to mutate shared state. *Split brain* is conflicting active ownership among separated nodes. *Hermetic build* describes a build whose relevant inputs are explicitly isolated/controlled. *Reproducible build* means equivalent declared inputs produce identical output according to the chosen reproducibility definition. *Drain* means stop assigning new work while allowing or transferring existing work. *Immutable infrastructure* means replacement from declared artefacts/configuration is preferred to indefinite in-place mutation.

For further study, these are the highest-value primary or authoritative references, ordered roughly from Linux foundations outward:

1. **Linux kernel — [Control Group v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html).** Read this to understand the actual kernel resource-control model underneath containers and systemd. citeturn417189search0
2. **Linux kernel — [OverlayFS](https://docs.kernel.org/filesystems/overlayfs.html).** Essential for understanding image layering, copy-up behaviour and why container writable layers are not generic durable storage. citeturn417189search2
3. **man-pages — [`namespaces(7)`](https://man7.org/linux/man-pages/man7/namespaces.7.html).** The cleanest first-principles description of the Linux isolation primitives used by containers. citeturn417189search4
4. **systemd — [`systemd.exec`](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) and [`systemd.resource-control`](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html).** Connects service lifecycle, directory semantics, sandboxing and cgroup resource management. Pages referenced as current online manuals, retrieved 26 November 2026. citeturn417189search5turn310803search4
5. **OCI — [Runtime Specification](https://specs.opencontainers.org/runtime-spec/) and [Image Specification](https://github.com/opencontainers/image-spec/blob/main/spec.md).** The best way to distinguish a container's execution contract from its image/layer format. citeturn830023search6turn993260search2
6. **PostgreSQL 19 — [WAL reliability](https://www.postgresql.org/docs/current/wal-reliability.html) and [WAL runtime configuration](https://www.postgresql.org/docs/current/runtime-config-wal.html).** A concrete, rigorous treatment of application durability, fsync and storage acknowledgement. PostgreSQL 19 is the current documentation line retrieved 26 November 2026. citeturn571550search0turn571550search1
7. **BuildKit — [README](https://github.com/moby/buildkit/blob/master/README.md) and [`buildkitd.toml`](https://github.com/moby/buildkit/blob/master/docs/buildkitd.toml.md).** Useful for understanding remote builders, cache export/import and policy-driven garbage collection. These are living upstream documents, so pin the deployed BuildKit release when converting examples into production configuration. citeturn108920search0turn993260search8
8. **[Reproducible Builds definition](https://reproducible-builds.org/docs/definition/) and [SLSA threats](https://slsa.dev/spec/v1.1-rc2/threats).** Connect build reproducibility to supply-chain trust and cache poisoning. citeturn108920search12turn108920search44
9. **Kubernetes — [Components](https://kubernetes.io/docs/concepts/overview/components/), [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), [resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) and [node draining](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/).** Useful even when you do not intend to adopt Kubernetes because the docs make control-plane, storage and lifecycle abstractions explicit. Current documentation retrieved 26 November 2026; resource/storage pages reflect the contemporary Kubernetes 1.37 documentation set where version-labelled. citeturn433296search1turn499334search0turn499334search4turn499334search6
10. **NIST — [SP 800-209](https://csrc.nist.gov/pubs/sp/800/209/final).** High-value vendor-neutral storage-security and recovery context. The linked publication is the 2020 final; [Revision 1 IPD](https://csrc.nist.gov/pubs/sp/800/209/r1/ipd) remains draft as of 26 November 2026. citeturn961535search1turn961535search0
11. **NIST — [SP 800-190](https://csrc.nist.gov/pubs/sp/800/190/final).** Still useful for container threat modelling, particularly image, registry, orchestrator and host boundaries. citeturn830023search0
12. **CNCF — [Cloud Native Security Whitepaper v2](https://tag-security.cncf.io/community/resources/security-whitepaper/v2/cloud-native-security-whitepaper/).** Helpful for thinking across supply chain, infrastructure, workload and control planes without reducing the problem to one orchestrator. citeturn830023search1
13. **Google SRE — [Launch Checklist](https://sre.google/sre-book/launch-checklist/) and [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/).** Strong practical material on failure domains, capacity, overload, canaries and recovery testing. citeturn666710search2turn666710search4
14. **ISO official catalogue — [ISO/IEC 27001:2022](https://www.iso.org/standard/27001), [ISO/IEC 27002:2022](https://www.iso.org/standard/75652.html), [ISO/IEC 27040:2024](https://www.iso.org/standard/80194.html), [ISO 22301:2019](https://www.iso.org/standard/75106.html).** Use these pages to verify edition and public scope; use licensed copies for formal clause/control mapping. citeturn210180search0turn210180search1turn210180search2turn210180search4
15. **Linux manual — [`fstrim(8)`](https://man7.org/linux/man-pages/man8/fstrim.8.html), [`unlink(2)`](https://man7.org/linux/man-pages/man2/unlink.2.html) and [`quotactl(2)`](https://man7.org/linux/man-pages/man2/quotactl.2.html).** Small documents with large operational value: they explain why deleted files may still occupy space, how thin/SSD discard works, and how filesystem quotas differ from cgroup limits. citeturn248899search0turn248899search30turn244401search0

The practical conclusions are compact even though the machinery underneath them is not:

- **Classify state before moving it.** The most important categories are ephemeral, reconstructible, operational, authoritative, identity/secrets and retained evidence; “volume” is not a state class.
- **Make replaceability an observed property.** Provision, canary, drain, destroy and rebuild regularly enough that hidden dependencies are discovered before an incident.
- **Put boundaries where lifecycle, trust, resource demand or failure consequence diverge.** Containers, VMs and physical hosts are progressively different boundaries, not interchangeable synonyms.
- **Separate admission control from resource enforcement.** Job concurrency, cgroups, I/O limits, filesystem quotas and security policy each constrain different failure modes.
- **Treat build caches as performance state, not truth.** Clean builds must remain possible, and shared caches require a trust model.
- **Treat database durability as an end-to-end storage contract.** WAL/fsync, replication, fencing, backup and restoration solve different pieces of the problem.
- **RAID is availability, replication is availability/copying, snapshots are recovery points, and independent backups are recovery insurance.** None substitutes automatically for the others.
- **Choose orchestration from operational economics rather than fashion.** systemd can be enough for one stable host; VMs plus containers cover a large middle ground; simple schedulers and Kubernetes pay off when scheduling and lifecycle automation exceed their own complexity cost.
- **Manage garbage collection with deletion contracts and pressure signals.** Verify bytes, inodes, open-deleted files and physical thin allocation separately.
- **Measure recovery.** A system's real RPO and RTO are the results of its last successful realistic restore/failure drill, not values written in an architecture document.
