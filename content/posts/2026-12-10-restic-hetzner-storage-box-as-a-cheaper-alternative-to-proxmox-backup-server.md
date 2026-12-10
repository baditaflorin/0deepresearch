---
title: Restic + Hetzner Storage Box as a cheaper alternative to Proxmox Backup Server
date: 2026-12-11T01:00:00
draft: false
description: 'Restic backed by a Hetzner Storage Box BX31 is **a credible low-cost off-site backup layer for Proxmox**, but it is **not a drop-in replacement for Proxmox Backup Server**. The fundamental reason is architectural: PBS participates directly in the Proxmox/QEMU backup path, understands VM block devices, dirty bitmaps, guest metadata and Proxmox backup semantics, whereas restic sees files or byte streams. Proxmox VE 9.3 is current as of late November 2026 and PBS 4.2 is the current major PBS release; PBS remains the native integration path for incremental VM backup and live restore. citeturn958558search16turn958558search0turn958558search20'
---

# Restic + Hetzner Storage Box as a cheaper alternative to Proxmox Backup Server

## Executive conclusion

Restic backed by a Hetzner Storage Box BX31 is **a credible low-cost off-site backup layer for Proxmox**, but it is **not a drop-in replacement for Proxmox Backup Server**. The fundamental reason is architectural: PBS participates directly in the Proxmox/QEMU backup path, understands VM block devices, dirty bitmaps, guest metadata and Proxmox backup semantics, whereas restic sees files or byte streams. Proxmox VE 9.3 is current as of late November 2026 and PBS 4.2 is the current major PBS release; PBS remains the native integration path for incremental VM backup and live restore. citeturn958558search16turn958558search0turn958558search20

The cheapest **reliable** design is therefore usually not “replace PBS with restic everywhere”. It is one of these two patterns:

| Design | Cost | Reliability | RPO/RTO | My assessment |
|---|---:|---|---|---|
| `vzdump → local staging → restic → BX31` | Lowest | Good if engineered carefully | Moderate | **Best ultra-budget design** |
| Small local PBS + independent restic/DB backups to BX31 | Low–moderate | Very good | Good | **Best value overall** |
| Local PBS + second remote PBS sync | Higher | Excellent | Best | Best operationally |
| PBS datastore directly on Storage Box via sshfs/rclone | Low | Poor/unsupported-ish | Poor | **Do not do this** |
| Restic directly over live VM disk files | Low | Unsafe | Undefined | **Do not do this** |

The important distinction is that `vzdump` still does the Proxmox-aware VM/LXC snapshotting in the first design. Restic merely becomes the encrypted, deduplicating transport and retention layer. Proxmox explicitly states that `vzdump` creates consistent snapshots of running KVM guests and containers, and that QEMU live backup works independently of the underlying storage technology. citeturn375057search0turn130542search0

For PostgreSQL, neither PBS nor whole-VM restic backups should be your primary database recovery mechanism if PITR matters. Use PostgreSQL-native WAL archiving plus `pg_basebackup`, pgBackRest, Barman or WAL-G, and treat VM-level backup as the machine-disaster layer. PostgreSQL's own documentation explicitly describes base backups plus continuous WAL archiving as the mechanism for point-in-time recovery. citeturn465991search0turn465991search1

The BX31 itself is unusually cost-effective: 10 TB, unlimited advertised traffic, 10 concurrent connections, up to 30 snapshots and 100 sub-accounts, with SFTP, SCP, rsync, Borg, restic and other protocols supported. Hetzner's current published base price is €20.80/month excluding VAT; for a Romanian consumer account at 19% VAT that is about **€24.75/month**, or **€297/year**. EU businesses with a valid VAT ID are invoiced under reverse charge. citeturn291818search0turn489184search2turn536365search2

The rest of this report explains where that bargain is genuine and where using PBS still earns its keep.

## What each approach can actually protect

The easiest way to evaluate the premise is by recovery object rather than backup software.

| Workload / state | PBS native | `vzdump` + restic | Restic inside guest | Specialist tool |
|---|---|---|---|---|
| QEMU VM disks while VM runs | **Supported, excellent** | **Supported**, via `vzdump` | File-level only | — |
| VM filesystem/application consistency | Guest-agent dependent | Guest-agent dependent | Tool/application dependent | App-native preferable |
| VM RAM / execution state | **No** | **No** | No | Live migration / HA, not backup |
| VM live migration capability | Not a backup feature | No | No | PVE cluster/storage feature |
| VM configuration | Yes | Yes, inside vzdump archive | No | Host config backup |
| EFI vars disk | Yes when configured as VM disk | Yes | No | — |
| TPM state disk | Yes | Yes | No | — |
| cloud-init disk/config | Generally represented via VM config/storage | Yes where part of guest config/storage | No | Host config additionally |
| LXC root filesystem | Yes | Yes | Files possible | — |
| LXC managed volume mount points | Yes if backup-enabled | Yes if backup-enabled | Yes | — |
| LXC bind/device mounts | **No payload** | **No payload** | Potentially yes | Host/filesystem backup |
| PostgreSQL crash recovery | Yes at VM level | Yes at VM level | Possible | PostgreSQL-native preferred |
| PostgreSQL PITR | **No** | **No** | Only if explicitly implemented | **pgBackRest/Barman/WAL** |
| Docker named volumes | Included if inside backed-up filesystem | Included if inside backed-up filesystem | Yes | App-specific hooks |
| External Docker mounts | Only if backing storage covered | No unless separately backed up | Yes if guest can see them | Host/storage backup |
| PVE `/etc/pve` cluster config | Not automatically part of guest backup | No unless separately included | N/A | restic/Borg/PBS client |
| Proxmox host OS | PBS client possible | restic/Borg possible | N/A | Config + rebuild usually better |
| Instant/live restore | **Yes for PBS-backed VMs** | No | No | — |

Proxmox describes its VM backup as a live disk backup, not a memory snapshot. A Proxmox staff answer is explicit that `vzdump` backs up the disks and does **not** include VM RAM. Thus, after recovery, the VM boots from restored persistent storage; it does not resume at the exact CPU/RAM state it had when the backup was taken. citeturn544882search0turn375057search0

That distinction matters because three different ideas are often conflated:

**Live backup** means the VM keeps running while its disks are captured consistently. Proxmox supports this. **Runtime-state backup** would preserve RAM, CPU/device state and active sockets; normal PVE/PBS backup does not. **Live migration** moves an executing VM between hosts and can preserve runtime state, but that is an availability feature, not an archival backup mechanism. Proxmox explicitly separates backup/restore from shared-storage live migration in its product documentation. citeturn834824search2

### QEMU virtual machines

`vzdump --mode snapshot` uses QEMU's backup mechanism while the guest continues running. Proxmox's backup design does not rely on the storage backend having native snapshot support; the QEMU backup mechanism itself creates a consistent point-in-time view. citeturn958558search29turn375057search0

If QEMU Guest Agent is enabled, Proxmox can freeze and thaw guest filesystems around the snapshot boundary. That raises the quality of the backup from merely crash-consistent toward filesystem-consistent. Application consistency still requires application-aware hooks where necessary; PostgreSQL, MySQL, Exchange and similar systems should not be treated as equivalent to static files merely because a filesystem freeze succeeded. Proxmox forum guidance confirms that guest-agent freeze/thaw is issued automatically for snapshot backups when the agent is enabled. citeturn375057search1

EFI and TPM devices are backed up as VM storage devices when they are part of the VM configuration. Actual vzdump logs show `tpmstate0` being explicitly included, and EFI disks follow the same storage-backed model. citeturn544882search3turn375057search8

The key PBS advantage is incremental operation. Proxmox says PBS sends only newly changed chunks and maintains deduplication server-side; PVE can also exploit QEMU dirty bitmaps for fast incremental backup. Ordinary file-based `vzdump` output is a new full archive for every run, even if restic subsequently deduplicates portions of it. citeturn291818search6turn375057search2

### LXC containers

Proxmox container backups cover the root filesystem and managed mount-point volumes selected for backup. **Bind mounts and device mounts are a sharp edge**: their data is not included because they are managed outside PVE's storage layer. Proxmox staff explicitly recommends backing those datasets independently either from the host or from within the container. citeturn804404search3turn804404search5

This produces a common false sense of security: restoring an LXC may restore the mount configuration while the actual content behind the bind mount is missing. That must be in your restore test matrix.

### Docker and application storage

Docker data under `/var/lib/docker`, or a named volume that physically resides inside the VM/LXC root filesystem, is captured by the encompassing VM/LXC backup. Proxmox staff confirms that `/var/lib/docker` is included unless it is located on a separately mounted or bind-mounted filesystem. citeturn804404search3

That still does not make the application backup logically consistent. For databases, queues and distributed systems, application-native export/checkpoint mechanisms remain superior. Restic supports running a command and backing up its standard output with `--stdin-from-command`, and unlike a raw pipe it will propagate the source command's failure rather than silently create an empty backup. citeturn598491search2

### Proxmox node and cluster configuration

The PVE cluster filesystem under `/etc/pve` contains VM/LXC configurations, storage definitions, users, ACLs, authentication keys, API tokens, SDN configuration and other cluster metadata. Proxmox documents these files explicitly. citeturn834824search3

I would separately back up at least:

```text
/etc/pve
/etc/network
/etc/hosts
/etc/resolv.conf
/etc/apt
/etc/default
/etc/modprobe.d
/etc/modules
/etc/systemd/system
/root
/usr/local
```

plus storage-specific material such as ZFS pool layout documentation, Ceph configuration where applicable, custom hooks/scripts, encryption keys, VLAN/bridge configuration, UPS configuration and hardware inventory.

A clean host rebuild plus restoration of known configuration is generally safer than treating a complete PVE root filesystem as a bare-metal image. PBS's `proxmox-backup-client` can back up arbitrary hosts and explicitly supports file archives and raw block-device images; it also preserves Linux metadata such as ACLs and xattrs through its pxar format. citeturn804404search0turn804404search2

Restic also preserves normal Unix ownership, ACLs and extended attributes and can recreate sparse regions on restore by detecting zero runs, although its sparse-file representation differs from native sparse storage. citeturn598491search6

## Restic versus PBS at the data-path level

The largest hidden assumption in “restic is cheaper PBS” is that both tools deduplicate the same thing. They do not.

PBS receives VM block data directly from the Proxmox backup protocol. Its server-side content-addressed chunk store can therefore identify blocks across successive VM backups and across guests, while PVE's dirty bitmap means a subsequent VM backup may need to inspect/send only changed areas. Each logical backup remains independently restorable even though physical chunks are shared. citeturn291818search6turn291818search7

Restic operates against files or byte streams. It splits input into content-defined chunks, hashes them, encrypts them and stores each unique chunk once. Repository format v2 can additionally compress data using zstd. Restic 0.20.0, released on 19 November 2026, is the current release. citeturn598491search1turn598491search4turn618737search4

That distinction creates four important behaviours.

### Uncompressed vzdump archives

Suppose you generate an uncompressed `.vma` or LXC backup into local staging and then run restic over it. Restic's content-defined chunking can recognise unchanged byte ranges even when their absolute offset changes, so repeated VM content can deduplicate reasonably well. The VMA format is itself designed for sparse/out-of-order VM backup data. citeturn130542search0turn598491search0

However, **PVE must still create and read the whole logical backup**, and restic must inspect the file sufficiently to find changed chunks. You therefore save remote bandwidth and repository capacity, but you do not obtain PBS's dirty-block backup efficiency.

For a 2 TB VM with 30 GB/day of real changes:

```text
PBS path:
roughly changed blocks → network → PBS
≈ tens of GB/day

vzdump + restic path:
up to ~2 TB guest disk read / VMA generation
→ restic content scan
→ perhaps tens of GB uploaded
```

The second system can therefore have a respectable network RPO while producing dramatically more local disk I/O.

### Compressed vzdump archives

A compressed `vzdump-qemu-*.vma.zst` is attractive for raw storage savings, but it is the worst input if your goal is cross-backup restic deduplication. A small modification in the original stream can change large amounts of downstream compressed output. Restic will subsequently attempt content-defined chunking on those already-compressed bytes, but much of the structural similarity has been destroyed.

Hence for the restic design I would generally choose:

```text
vzdump compression: off
restic repository compression: auto/fastest
```

rather than:

```text
vzdump zstd
→ restic over compressed VMA
```

Restic repository format v2 supports zstd compression natively, so allowing restic to see the uncompressed source gives its deduplication engine the best chance to identify repeated content. citeturn598491search1turn598491search4

This is an engineering recommendation rather than a Proxmox guarantee; benchmark it on your own workloads because database pages, encrypted guest disks and high-churn VM filesystems may deduplicate poorly.

### Sparse disks

Restic does not store sparse-file holes as special metadata; zero bytes are chunked, compressed and deduplicated, and the restore path can optionally recreate holes. This is acceptable for staged VMA files but it is not as elegant as PBS's block-native representation. citeturn598491search6

### Backup staging

A restic-over-vzdump design normally needs local staging space approximately equal to the largest concurrent uncompressed backup. If backups are sequential:

\[
S_{stage} \geq \max_i(B_i) \times H
\]

where \(B_i\) is the generated backup size and \(H\) is a safety factor; I would use \(H \approx 1.2-1.5\).

If two large jobs can overlap:

\[
S_{stage} \geq \sum_{i=1}^{C} B_{largest,i}\times H
\]

where \(C\) is your backup concurrency.

A streaming pipeline removes most staging capacity but is harder to validate, resume and independently verify. Restic explicitly warns that raw stdin cannot detect whether the upstream producer produced complete data; `--stdin-from-command` is safer because restic checks the program exit status. citeturn598491search2

For virtual-machine disaster recovery I favour staging despite the disk requirement: it gives you a real VMA archive that can be sanity-checked before shipping and separates “Proxmox backup succeeded” from “offsite upload succeeded”.

## PostgreSQL, application consistency and high-value data

Whole-VM backup and database backup should be treated as complementary layers.

PostgreSQL's native PITR model consists of a **base backup plus a continuous chain of archived WAL segments**. Recovery restores the base backup and replays WAL until the desired timestamp, restore point or transaction boundary. PostgreSQL explicitly states that a base backup can be taken from a running server and that continuous WAL archiving enables recovery to arbitrary points after the base backup. citeturn465991search1turn465991search3

That means a VM backup every six hours gives you a nominal six-hour VM RPO, whereas continuous WAL shipment can bring PostgreSQL's database RPO down toward the WAL archival interval, often measured in seconds to minutes.

For production PostgreSQL I would use this hierarchy:

| Layer | Purpose | Suggested mechanism |
|---|---|---|
| VM/LXC image | Whole machine disaster | PBS or `vzdump + restic` |
| PostgreSQL base backup | Database recovery anchor | pgBackRest or `pg_basebackup` |
| WAL archive | PITR | pgBackRest/Barman/WAL-G |
| Optional logical dump | Schema/table portability | `pg_dump` / `pg_dumpall` |
| Restore validation | Detect unusable backups | `pg_verifybackup` + test restore |

PostgreSQL 18's `pg_basebackup` supports both normal base backups and incremental backup workflows, and `pg_verifybackup` verifies files against the backup manifest, although PostgreSQL itself still recommends real restore testing because manifest verification cannot prove every aspect of usability. citeturn465991search2turn465991search4

### pgBackRest is particularly attractive with Storage Box

pgBackRest currently supports an SFTP repository directly. Its own documentation notes that SFTP is relatively slow compared with local/object backends and recommends increasing `process-max` to parallelise transfer. That matches the BX31 model well, provided you remain under Hetzner's ten-connection ceiling. citeturn465991search5turn291818search3

A conceptual configuration is:

```ini
[prod]
pg1-path=/var/lib/postgresql/18/main

[global]
repo1-type=sftp
repo1-sftp-host=uXXXXX.your-storagebox.de
repo1-sftp-host-user=uXXXXX-subaccount
repo1-path=/pgbackrest
repo1-cipher-type=aes-256-cbc
repo1-cipher-pass=<stored-outside-server>
repo1-retention-full=4
repo1-retention-diff=14
process-max=4
start-fast=y
```

The exact PostgreSQL directory and authentication options depend on your distribution and deployment; the point is that PostgreSQL data can be written directly to its own Storage Box sub-account instead of being multiplexed through the VM archive.

This is also a valuable ransomware boundary: compromising the PVE host need not automatically expose the PostgreSQL repository's retention credentials.

### Barman and WAL-G

Barman's current cloud implementation focuses heavily on S3-compatible object storage rather than Storage Box-style SFTP. It supports S3 base backups and WAL archiving, with parallel WAL upload support. citeturn465991search6turn465991search7

That becomes relevant because PBS itself now supports S3-compatible datastore backends. S3 support began as a technology preview in PBS 4.0 and has since graduated to supported status in PBS 4.2-era releases. citeturn618737search3turn814040search4

So for databases, a Hetzner Object Storage bucket may be operationally cleaner than forcing everything through BX31 even though the Storage Box is materially cheaper per TB.

## Hetzner BX31 economics, throughput and failure model

BX31 currently provides 10 TB for €20.80/month before VAT, 30 manual/automatic snapshot slots, 10 simultaneous connections and unlimited advertised traffic. Storage Box data is RAID-protected and block checksums are used, but Hetzner explicitly says the data is not mirrored to another server; the disks remain on one host system. citeturn489184search1turn291818search0

For a Romanian individual or non-VAT-registered entity at 19% VAT:

\[
€20.80\times1.19 = €24.752/month
\]

\[
€24.752\times12 = €297.02/year
\]

For a Romanian business with a valid intra-EU VAT number, Hetzner documents reverse-charge invoicing rather than German VAT collection. citeturn536365search2

### Storage sizing

Let:

- \(D\) = current protected logical data
- \(c\) = compression/deduplication ratio expressed as physical/logical
- \(r\) = daily unique change fraction
- \(N\) = retained days
- \(M\) = monthly/weekly long-term unique data overhead
- \(s\) = Storage Box snapshot overhead
- \(h\) = operational headroom

Then an approximate restic capacity requirement is:

\[
C \approx D\times c + D\times r\times N\times c + M + s
\]

and I would require:

\[
C \leq 0.75\text{–}0.80 \times StorageBoxCapacity
\]

rather than filling BX31 close to 10 TB.

Example: 4 TB live logical data, 2% unique daily churn, 30-day retention and physical ratio \(c=0.70\):

\[
4\times0.70 + 4\times0.02\times30\times0.70
=2.8+1.68
=4.48\text{ TB}
\]

before snapshots/headroom.

For VM images containing encrypted filesystems, compressed media or database pages, assume \(c\) much closer to 1 until your own restic statistics prove otherwise. Restic's `stats --mode raw-data` is specifically designed to report how much unique repository data actually exists after deduplication/compression. citeturn598491search6

### Hetzner snapshots are useful, but not another backup

Storage Box snapshots are ZFS-style snapshots of that same Storage Box. Hetzner explicitly warns that they are **not independent full backups** and cannot be used to create a new Storage Box after loss of the original. They consume quota only for changed/deleted file blocks and are excellent protection against accidental deletion or a compromised restic client deleting repository files, but they do not satisfy geographic/media independence. citeturn291818search4turn536365search4

For this design I would schedule BX31 snapshots separately from restic retention:

```text
restic snapshots: daily/hourly according to policy
Storage Box snapshots: daily, independent retention
```

The snapshot schedule should be controlled through the Hetzner account rather than credentials present on the PVE host.

### Throughput

Hetzner publishes a maximum of 10 concurrent Storage Box connections, not a guaranteed MB/s rate. Its documentation even warns rclone users that excessive SFTP checkers can hit that connection limit. citeturn291818search3

Restic defaults to five backend connections, which is a sensible starting point for BX31. Restic documentation warns that increasing backend concurrency can help high-latency storage but can also decrease performance when overdone. citeturn598491search4

Independent benchmarks show large variation. One published Storage Box test measured around **71.7 MB/s SFTP upload** for a 10 GB file, while community reports range from single-digit MB/s through hundreds of Mbit/s depending on location, server, protocol and Storage Box host. These are community measurements, not Hetzner SLAs. citeturn629923search1turn629923reddit46turn629923reddit49

For design purposes, use conservative throughput \(T\), not the best benchmark:

\[
RTO_{transfer} = \frac{RestoreBytes}{T}
\]

At sustained 40 MB/s:

| Restore size | Network transfer only |
|---:|---:|
| 500 GB | ~3.5 h |
| 1 TB | ~6.9 h |
| 2 TB | ~13.9 h |
| 5 TB | ~34.7 h |

At 80 MB/s those times approximately halve.

PBS live restore can start a VM before all blocks have been restored; a restic/vzdump design cannot. Proxmox calls out live restore specifically as a PBS benefit. citeturn375057search0

That is one of the largest RTO differences between the two systems.

### Object Storage comparison

Hetzner Object Storage is S3-compatible and now charges a base fee including 1 TB storage and egress, with extra storage and outgoing traffic billed separately. Hetzner's documentation confirms that S3 API operations themselves are free and that storage is spread across multiple servers with erasure coding, unlike a Storage Box's single-host RAID design. citeturn773131search2turn773131search3

PBS 4.2 can therefore use Hetzner Object Storage as an S3-backed datastore directly. PBS's S3 datastore keeps a local cache and stores metadata/chunks in the object store. citeturn618737search3turn814040search4

This has a higher € per TB cost than BX31 but recovers much of the PBS-native behaviour. For environments where RTO and operator time are worth more than tens of euros per month, it deserves serious consideration.

## Security, corruption resistance and disaster recovery

Restic encrypts repository content client-side, so Storage Box administrators cannot interpret the backup without the repository password/key. Its repository objects are content-addressed and authenticated, and `restic check` can verify repository structure and optionally reread stored data. citeturn598491search0turn598491search4

But **encryption is not ransomware protection**. A client holding normal SFTP write/delete credentials can delete the encrypted repository just as effectively as an unencrypted one.

Restic recommends append-only repository designs where the backup client cannot delete objects and retention/pruning is performed from a separate trusted administrative client. citeturn598491search3

Hetzner's Borg implementation can support append-only repository behaviour, making Borg unusually interesting on Storage Box. Hetzner runs Borg server-side and officially exposes Borg 1.1, 1.2 and 1.4 via `--remote-path`; it also documents append-only operation. citeturn291818search3

This is one area where **Borg is arguably a better native fit for Storage Box than restic**. Restic is more backend-agnostic, but Borg gets to execute the repository process on Hetzner's side rather than manipulating the repository through generic SFTP. If your only offsite target will ever be Storage Box, I would benchmark Borg before standardising on restic.

### Credential separation

Use separate Storage Box sub-accounts such as:

```text
/pve-vzdump
/postgres
/host-config
/docker-app
```

and give each workload only its own key. BX31 supports up to 100 sub-accounts, each scoped to its own starting directory. citeturn291818search0turn536365search0

Keep these credentials separate:

```text
PVE → VM-backup sub-account
PostgreSQL → pgBackRest sub-account
maintenance machine → full repository/prune credentials
Hetzner Console → snapshot/control-plane credentials
```

A compromise of one workload should not imply deletion rights over every backup family.

### Checks

For restic:

```bash
restic check
restic check --read-data-subset=10%
```

with a periodic full `--read-data` audit.

For PostgreSQL:

```bash
pg_verifybackup /restore/test-basebackup
```

followed by actually launching PostgreSQL and running application-level sanity queries.

For PBS, scheduled verification checks backup manifests and SHA-256 chunk integrity and is a first-class datastore function. citeturn291818search7turn465991search4

Verification is not equivalent to recovery testing in any of the systems.

### Complete-host-loss runbook

For the `vzdump + restic` architecture, assume the original PVE host, root disk and guest storage are all gone.

Install the same or newer compatible PVE release on replacement hardware. Restore network/storage definitions and any required encryption keys from the host-config repository. Recreate or reconnect the guest storage. Restore the desired VMA/LXC archive from restic to a local directory. Run a normal Proxmox restore, for example:

```bash
restic restore latest \
  --tag pve-vm-101 \
  --target /var/lib/vz/restore

qmrestore \
  /var/lib/vz/restore/path/to/vzdump-qemu-101-YYYY_MM_DD-HH_MM_SS.vma \
  101 \
  --storage local-lvm
```

For an LXC backup:

```bash
pct restore 201 \
  /var/lib/vz/restore/path/to/vzdump-lxc-201-YYYY_MM_DD-HH_MM_SS.tar \
  --storage local-lvm
```

Then validate VM configuration, NIC MACs, bridges, EFI/TPM state, storage targets and guest-agent status before starting production traffic.

For PostgreSQL PITR, restore the database base backup separately, configure the WAL restore source, set `recovery_target_time` or an equivalent recovery target and allow PostgreSQL to replay WAL to that point. PostgreSQL documents precisely this restore model. citeturn465991search1

A PBS disaster is materially simpler: install a replacement PVE node, reconnect the PBS datastore and restore directly from the PVE interface, potentially using live restore. citeturn958558search19turn375057search0

## Recommended architecture and concrete operating model

The architecture I would deploy for a cost-conscious but serious Proxmox environment is:

```text
                   ┌──────────────────────┐
                   │      PVE cluster     │
                   │                      │
                   │ VMs / LXCs / Docker │
                   └──────────┬───────────┘
                              │
                 VM/LXC native backup
                              │
                      ┌───────▼───────┐
                      │ local staging │
                      │ or local PBS  │
                      └───────┬───────┘
                              │
                ┌─────────────┴────────────┐
                │                          │
        restic/Borg offsite       PBS native restore
                │                  if local PBS used
                ▼
        Hetzner BX31
        separate subaccounts
                ▲
                │
      PostgreSQL pgBackRest
      host config / bind mounts
```

The recommendation changes with your recovery target.

### Ultra-budget option

Use native PVE `vzdump` locally, then restic the resulting uncompressed backup files to BX31.

Illustrative flow:

```bash
VMID=101
STAGE=/backup/staging

vzdump "$VMID" \
  --mode snapshot \
  --dumpdir "$STAGE" \
  --compress 0

restic \
  -r sftp:storagebox-pve:restic-pve \
  backup "$STAGE" \
  --tag "pve-vm-$VMID"

restic \
  -r sftp:storagebox-pve:restic-pve \
  check

# only delete the staging archive after restic succeeded
```

Use an SSH alias similar to:

```sshconfig
Host storagebox-pve
    HostName uXXXXX.your-storagebox.de
    User uXXXXX-sub1
    Port 23
    IdentityFile /root/.ssh/storagebox-pve
    ServerAliveInterval 60
    ServerAliveCountMax 240
```

Restic recommends SSH keepalive settings for SFTP because long scans of unchanged local files may otherwise leave the remote connection idle long enough to be closed. citeturn598491search5

Retention could be:

```bash
restic forget \
  --keep-hourly 24 \
  --keep-daily 14 \
  --keep-weekly 8 \
  --keep-monthly 12 \
  --prune
```

Do pruning from a separate maintenance context if you want meaningful ransomware separation, because `forget --prune` necessarily requires delete access. citeturn598491search3

Enable independent Hetzner automatic snapshots as a second deletion barrier. They are not another offsite copy but are very useful protection against repository damage/deletion. citeturn536365search4

**Pros:** approximately €25/month gross for 10 TB, no PBS server, encrypted, flexible, good file-level backup capability, easy to use for host configs and bind-mounted datasets as well.

**Cons:** full VMA generation/read workload, weaker VM incrementals, no PBS live restore, slower DR, more custom scripting, more restore testing, no unified PVE backup UI, and potentially poor restic dedupe if you store compressed vzdump archives.

### Best-value option

Run **a small local PBS datastore** for the short retention window and use BX31 for the long-term/offsite tier.

Keep, for example:

```text
PBS:
24 hourly
7 daily
4 weekly

BX31:
14 daily
8 weekly
12 monthly
```

The local PBS gives you native incremental backups, fast everyday recovery, dirty-bitmaps, verification and live restore. The Storage Box carries the cheap catastrophic-loss copy.

There is one important caveat: I would **not** simply restic the live PBS datastore directory while PBS is modifying/pruning it. A PBS datastore is a content-addressed database-like structure of manifests, indexes and chunks, and consistency across those objects matters. PBS's supported offsite replication mechanism is PBS-to-PBS sync. A remote is explicitly another PBS installation, not a generic SFTP target. citeturn814040search7turn814040search3

Instead, use BX31 for a second independent PVE `vzdump` schedule or for application-specific data, while PBS remains the primary fast backup system.

This deliberately duplicates some backup work, but it removes a correlated-format failure mode and avoids trying to fake PBS replication onto an SFTP filesystem.

### Best fully native design

If budget permits, run local PBS and a second PBS instance offsite. PBS remote sync only transfers changes since the prior sync and gives you a fully supported recovery chain. citeturn291818search7turn814040search7

The second PBS needs real storage. Proxmox recommends high-IOPS local storage and notes that many PBS operations are metadata-heavy. Proxmox staff specifically says FUSE backends such as sshfs/rclone are usually poor choices for a datastore. citeturn814040search6turn814040search5

Therefore, **PBS-on-a-cheap-VPS mounting BX31 via sshfs is not the clever bargain it initially appears to be**.

A better modern alternative is PBS 4.2 with an S3-backed datastore on Hetzner Object Storage. PBS's S3 backend is now supported and designed around a local cache rather than pretending a remote object store is a POSIX disk. citeturn618737search3turn814040search4

### Restore test matrix

The backup system should be accepted only after these tests succeed:

| Test | Pass condition |
|---|---|
| Linux VM full restore | Boots, filesystem clean, network works, services healthy |
| Windows VM restore | Boots, EFI correct, VSS-sensitive services healthy |
| TPM VM restore | TPM disk present; BitLocker/application still works |
| VM from running backup | Application data is consistent |
| LXC root restore | Container boots and UID mappings correct |
| LXC managed mount | Volume restored |
| LXC bind mount | Explicitly restored from separate backup |
| Docker host | Containers start; volumes contain expected data |
| PostgreSQL VM restore | Database starts and passes checks |
| PostgreSQL PITR | Recover to timestamp immediately before synthetic destructive transaction |
| `/etc/pve` recovery | Guest definitions/storage/network reconstructable |
| Total host loss | Bare PVE install to first production VM measured end-to-end |
| Repository corruption drill | `restic check` / PBS verify detects intentionally damaged test copy |
| Credential-loss drill | Encryption keys can be recovered from offline escrow |

I would run a small restore monthly, a PostgreSQL PITR test quarterly and a complete-host-loss exercise at least annually.

### Decision

The premise that a €20.80/month Storage Box plus restic can replace PBS is only half true.

It can replace the **storage cost** of PBS spectacularly well.

It cannot replace PBS's **Proxmox-aware incremental backup protocol, dirty-block efficiency, native lifecycle management, datastore verification, integrated restore UI and live restore**. PBS sends changed data incrementally and deduplicates server-side; restic sitting behind full `vzdump` archives necessarily operates one abstraction layer later. citeturn291818search6turn375057search0

For workloads with modest VM sizes and overnight backup windows, that difference may be irrelevant and the BX31/restic design is an excellent economic choice.

For multi-terabyte VMs, high churn, tight RPOs or short disaster RTOs, the operational cost of repeatedly generating full VMA streams quickly dominates the €20–€50/month hardware savings.

For PostgreSQL, the database itself deserves its own backup system regardless of whether PBS or restic wins the VM layer.

The strongest low-cost architecture is therefore **local PBS for short-term VM backups + Storage Box for independent offsite/application backups**, not “restic instead of PBS everywhere”. If even a local PBS box is too much infrastructure, then **PVE `vzdump` + uncompressed staging + restic/Borg BX31 + pgBackRest for PostgreSQL + separate host/bind-mount backups** is the cheapest design I would call production-worthy.

- **BX31:** 10 TB, ~€20.80/month net / ~€24.75 gross at 19% Romanian VAT, unlimited advertised traffic, 10 connections, 30 snapshots. citeturn291818search0turn536365search2
- **Restic:** excellent cheap offsite repository, but not a PBS-equivalent VM backup engine. citeturn598491search2turn291818search6
- **VMs/LXCs:** let `vzdump` or PBS create the consistent backup; do not restic raw live VM disks. citeturn375057search0
- **RAM/runtime:** neither normal PBS nor vzdump preserves running RAM state; backup and live migration solve different problems. citeturn544882search0
- **PostgreSQL:** use pgBackRest/`pg_basebackup` + WAL for PITR in addition to machine-level backup. citeturn465991search1turn465991search5
- **LXC bind mounts:** explicitly back them up separately; Proxmox does not include their data. citeturn804404search3
- **Best-value architecture:** short-retention local PBS plus independent BX31 backups; use PBS-to-PBS sync or PBS S3 when you need fully native offsite replication. citeturn814040search7turn618737search3
