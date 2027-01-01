# ODROID NVMe failure and recovery, December 31, 2026

**Service restored.** The ODROID-H2+ lost access to its Samsung 960 EVO, taking down DNS and several applications. We recovered the entire encrypted disk onto a Samsung 970 EVO 1 TB, repaired EXT4 and expanded the filesystem. Ubuntu booted from the original eMMC with 635 GiB available on the new data volume. All 54 containers were running and AdGuard answered DNS queries.

**The recurring controller failure remains unexplained.** The third recorded dropout happened during a day of heavy Gitea Actions activity. The evidence establishes the order of the storage and application failures, but leaves the trigger open. The kernel reported lost writes. Successful recovery checks cannot establish that every recent transaction survived.

## Timeline

Times are Pacific on the ODROID. The December failure at 10:47:20 PST was 11:47:20 Mountain and 18:47:20 UTC.

| Date and time in 2026 | Observation |
|---|---|
| Sep 6, 11:38:02 | Controller stopped responding and Linux disabled it after a failed reset. |
| Nov 12, 16:22:29 | Same failure on Linux 6.8.0-149, four and a half minutes after boot. EXT4 reported an aborted journal. The drive was still inaccessible at 16:51. |
| Dec 5, 14:15 | Start of the Ubuntu boot that ran through the December incident. |
| Dec 31, 01:00–01:02 | The hot backup log recorded Restic snapshot `e55f85c5` and job completion. |
| 10:38:02 | Last smartd sample before the failure. SSD temperature was 43 °C with zero media errors. |
| 10:47:20 | Linux 7.0.0-44 lost the NVMe controller. Within 25 ms, reset failed, writes failed and EXT4 aborted the journal. |
| 11:37–11:39 | SSH still worked. The NVMe reported 0 bytes and controller state `dead`. AdGuard had restarted 46 times. |
| 15:49:55 | Ubuntu started with the replacement SSD. The first PostgreSQL instances began recovery at 15:50:24. |
| 15:53:54 | First successful post-recovery DNS check in the captured logs. |
| 16:07:36 | Follow-up checks found no new storage errors. Both Plex databases passed integrity checks. |

## Why DNS failed while SSH still worked

The laptop lost DNS. On the host, `direnv` loaded `~/cloud-config/.envrc` but `ls -al` returned an input/output error (errno 5). The live mount table explained the split.

| Storage | Contents and effect |
|---|---|
| eMMC, `ubuntu-vg/ubuntu-lv` | Ubuntu root, system logs and `/var/lib/docker` stayed accessible. SSH and the Docker daemon continued running. |
| NVMe partition 3 → LUKS2 `data_crypt` → `data-vg/ubuntu-lv` | EXT4 mounted at `/mnt/data` with bind mounts at `/home/cloud/cloud-config` and `/home/cloud/cloud-data`. All three still showed `rw` when the controller was dead. EXT4 counted 12 errors. |
| P3 4 TB at `/mnt/media1` | About 2 TiB free, enough for a whole-disk image. The MX500 at `/mnt/media2` had only 451 GiB free. |

[AdGuard Home](../adguard/docker-compose.yml) uses host networking and reads its configuration from the NVMe. Its logs showed `read /opt/adguardhome/conf/AdGuardHome.yaml: input/output error`. Nothing listened on port 53 and queries to `127.0.0.1` were refused. BookOrbit and Immich PostgreSQL also reported unhealthy.

Before shutdown we captured the kernel ring buffer, historical journal, mount dependencies, SMART history and open file descriptors. Three kernel messages were particularly useful for identifying the failure boundary.

```text
nvme nvme0: controller is down; will reset: CSTS=0xffffffff, PCI_STATUS=0xffff
nvme 0000:01:00.0: Unable to change power state from D3cold to D0, device inaccessible
nvme nvme0: Disabling device after reset failure: -19
```

## Recovery and migration

### Preserve the disk before repairing it

The [hot backup](../backups/hot/backup.sh) was almost ten hours old. Its log and local snapshot cache agreed, but we did not test a restore. The [exclusion list](../backups/restic_exclude.txt) omits AdGuard, Plex, Traefik, Immich uploads and parts of Gitea. Recovering the disk offered the best chance of retaining those files and recent changes.

Ubuntu required the data volume at boot, the EXT4 entry had automatic checks disabled, and Docker was enabled. We requested an orderly shutdown, disconnected power and booted [SystemRescue from Ventoy](https://www.system-rescue.org/manual/Booting_SystemRescue/) with `nomdlvm` added to the SystemRescue boot entry. This prevented automatic LVM activation. The 960 EVO returned at full capacity. We left it locked and unmounted.

We identified the P3 by filesystem UUID `d1c178ac-6b10-4f5f-84f9-eb75e45740a7` and mounted it at `/mnt/recovery`. The image directory was `odroid-recovery-20261231`, created with `umask 077`. These commands record the actual rescue session. Device assignments can change between boots.

```sh
ddrescue -n -T 60s /dev/nvme0n1 nvme.img nvme.map
sync
ddrescuelog -t nvme.map
```

[GNU ddrescue](https://manpages.debian.org/testing/gddrescue/ddrescue.1.en.html) finished in 1 h 8 min 31 s. The rescue summary showed 100% rescued, zero read errors and zero bad areas. The image contained all 500,107,862,016 bytes, including both small partitions, the partition table and encrypted data.

### Rehearse journal recovery on a disposable snapshot

We attached `nvme.img` with `losetup --find --show --read-only --partscan`, unlocked partition 3 with `cryptsetup open --readonly` as `recovery_crypt` and restricted LVM discovery to that mapper device. LVM found one 464.24 GiB logical volume. We activated it with `activation { read_only_volume_list = ["data-vg"] }` and verified `RO=1` throughout the image stack. The usual `/dev/data-vg/ubuntu-lv` alias was missing. The working device was `/dev/mapper/data--vg-ubuntu--lv`, then `/dev/dm-3`.

`dumpe2fs -h` showed both `clean` and `needs_recovery`, a 1 GiB journal and a last check date of August 1, 2020. The first `e2fsck -fn` skipped journal replay. [debugfs](https://man7.org/linux/man-pages/man8/debugfs.8.html) mapped inode 18385 to `lidarr/config/lidarr.db-wal`. Its disputed extent matched the 43-block bitmap difference exactly.

We used an 8 GiB sparse file in `/dev/shm` as the writable layer of a [transient device-mapper snapshot](https://www.kernel.org/doc/html/latest/admin-guide/device-mapper/snapshot.html) called `recovery_test`. Only the snapshot accepted writes. This let us test [journal replay and repairs](https://man7.org/linux/man-pages/man8/e2fsck.8.html) without modifying the image.

| Check | Result |
|---|---|
| `e2fsck -E journal_only` followed by `e2fsck -fn` | The invalid Lidarr extent, inode block count and bitmap discrepancy disappeared. Directory structure, connectivity and reference counts passed. |
| `e2fsck -fp -E no_optimize_extents` | Corrected the remaining free-block and free-inode counters. Three optional extent optimizations were skipped. |
| Read-only mount with `ro,noload` | Both cloud directories were accessible. We discarded the RAM snapshot before swapping drives. |

### Restore to the 970 EVO and use the full drive

We powered down, removed the 960 EVO and installed a Samsung 970 EVO 1 TB (`MZ-V7E1T0`, firmware `2B2QEXE7`). We booted SystemRescue again and mounted the P3 read-only. Both NVMe drives used 512-byte logical sectors. The replacement passed SMART with 1% estimated endurance used and zero media errors.

The owner approved erasing the old Windows installation. We confirmed the unmounted 931.5 GiB 970 EVO was `/dev/nvme0n1` before clearing its old GPT with `sgdisk --zap-all`. The commands below describe the sequence on that drive. The clone shares the original identifiers, so we kept the old SSD disconnected.

| Stage | Action and verification |
|---|---|
| Copy | `dd` with 16 MiB blocks and `conv=fsync` wrote the image in about 22 minutes at 382 MB/s. `cmp` verified every image byte against the target before we changed the partition table. |
| Partition table | [`sgdisk -e`](https://manpages.debian.org/bookworm/gdisk/sgdisk.8.en.html) moved the backup GPT to the end. [`parted resizepart 3 100%`](https://man7.org/linux/man-pages/man8/parted.8.html) preserved sector 3,147,776 as the start and extended partition 3 to sector 1,953,525,134. The 512 MiB EFI and 1 GiB EXT4 partitions stayed unchanged. |
| Encryption and LVM | Opening partition 3 with the existing passphrase exposed 930 GiB through `data_crypt`. [`pvresize`](https://man7.org/linux/man-pages/man8/pvresize.8.html) made 465.75 GiB available to the volume group in addition to free space already inside EXT4. |
| Filesystem | We repeated the tested journal recovery and repair at the original size. [`lvextend -l +100%FREE`](https://man7.org/linux/man-pages/man8/lvextend.8.html) allocated the remaining extents to `data-vg/ubuntu-lv`, then [`resize2fs`](https://man7.org/linux/man-pages/man8/resize2fs.8.html) grew EXT4. |
| Reserved space | With the filesystem unmounted, [`tune2fs -m 1`](https://man7.org/linux/man-pages/man8/tune2fs.8.html) reduced the reserve from 5% to 1%. Available space rose from 597 to 635 GiB. About 9.3 GiB remains reserved for privileged processes. Ubuntu's root filesystem was unchanged. |

## Application checks and return to service

Before booting Ubuntu, we mounted the replacement read-only at `/mnt/restored`. We copied SQLite databases and their [WAL files](https://sqlite.org/wal.html) or [rollback journals](https://sqlite.org/lockingv3.html) to RAM so SQLite could recover the copies. All 13 offline `PRAGMA integrity_check` results were `ok`.

| Service | Evidence and outcome |
|---|---|
| Lidarr and Sonarr | Lidarr's shared-memory file and Sonarr's WAL were open during failed writes. Both databases passed, including Lidarr after journal replay. |
| Syncthing | Failed writes involved the main index and folder 0003. The main database and all nine folder databases passed. |
| Gitea | The database and rollback journal were timestamped 18:46 UTC. The copy passed. Inode 29099201, associated with a failed Gitea write, could not be mapped to a filename. |
| AdGuard | The 13 KiB, 524-line configuration was readable. After boot AdGuard listened on TCP and UDP port 53. A query for `www.google.com` via `127.0.0.1` succeeded. Laptop DNS was not independently verified. |
| Plex | The library WAL appeared in the failed writes. Both the library and blobs databases passed using [Plex SQLite](https://support.plex.tv/articles/repair-a-corrupted-database/) inside the running container. |
| PostgreSQL | Atuin, BookOrbit, Immich, Sure and Tandoor reported interrupted shutdowns, completed automatic recovery and accepted connections. These startup checks leave table-level integrity unverified. |
| MariaDB | The affected Vikunja inode mapped to a MariaDB error log. An authenticated query against `tasks` succeeded. Authelia and FreshRSS answered pings and reached connection readiness, with the system table issues described below. |

Ubuntu mounted `/mnt/data` and both bind mounts read/write. All 17 containers with health checks reported healthy. At four minutes the SSD was at 60 °C and one-minute load was 15.48. At 17 minutes those fell to 41 °C and 0.80. The new controller logged an invalid or missing SUBNQN at startup. No controller dropouts, storage I/O errors or EXT4 errors appeared in the follow-up check.

## Investigation into recurring failures

### What the build activity tells us

The last two smartd samples show 969 additional write units in 30 minutes, about 496 MB. From 10:38:02 to the rescue reading, the count increased by another 6,565 units, about 3.36 GB. Each [NVMe write unit](https://manpages.debian.org/testing/libnvme-dev/nvme_smart_log.2.en.html) represents 512,000 bytes. The latter interval spans the failure and power cycle. The counters give no timing within it.

The [Gitea service](../gitea/docker-compose.yml) stores its data on the affected volume. The kernel recorded a Gitea write failure after the controller disappeared. The Compose file does not locate the Actions runners. Compare runner hostnames and job times with 18:47:20 UTC before attributing CPU load or disk writes to builds. Check for a burst ending just before the failure as well as a burst in progress.

### SSD firmware and health

[Samsung's 500 GB support page](https://www.samsung.com/ca/support/model/MZ-V6E500BW/) lists firmware `3B7QCXE7` dated January 24, 2018. SystemRescue confirmed that exact revision is installed. An [earlier report to the Linux NVMe maintainers](https://lists.infradead.org/pipermail/linux-nvme/2017-September/012892.html) involved the same capacity and a suspend cycle. No verified Samsung release note connects this firmware to a fix for the ODROID failure.

SMART showed 34% estimated endurance used, 100% spare, zero media errors and zero warning-temperature minutes after the restart. The sampled temperatures of 43 °C before and 47 °C after are within [Samsung's operating range](https://download.semiconductor.samsung.com/resources/data-sheet/Samsung_SSD_960_EVO_Data_Sheet_Rev_1_2.pdf#page=3). The seven new error entries all said “Invalid Field in Command.” Neither those entries nor the additional unsafe shutdown identifies the original fault. A controller failure or short power interruption remains possible.

### ODROID board and firmware

Hardkernel lists the [H2](https://www.hardkernel.com/shop/odroid-h2/) with a J4105 and the [H2+](https://www.hardkernel.com/shop/odroid-h2plus/) with a J4115. Both use PCIe 2.0 ×4 for M.2. Check the adapter label against Hardkernel's 15 V, 4 A recommendation. A correct rating alone cannot rule out a failing adapter or board power issue.

Two community logs show the same `5.13` BIOS string with [a 2018 build](https://forum.archlinux.de/d/32263-odroid-h2-bildschirm-flackern) and [a 2020 build](https://forum.mikrotik.com/t/v7-14beta-testing-is-released/172080?page=21). This board reports an April 27, 2020 build and a J4115, identifying it as an H2+. The Hardkernel release number remains unverified. The ODROID forum and BIOS archive were inaccessible during research. No board-specific fix was verified.

### Linux power management

The kernel lost contact with the controller before EXT4 aborted its journal. All three incidents returned `CSTS=0xffffffff`. The [Linux NVMe driver](https://github.com/torvalds/linux/blob/v7.0/drivers/nvme/host/pci.c#L1703-L1725) prints the power-saving suggestion whenever it sees that value. The suggestion alone cannot identify the cause.

September and November returned `PCI_STATUS=0x10`, the ordinary [PCI capabilities-list bit](https://github.com/torvalds/linux/blob/v6.8/include/uapi/linux/pci_regs.h#L52). December returned `0xffff`, consistent with losing access to PCI configuration space too. Linux can [infer D3cold from a failed register read](https://github.com/torvalds/linux/blob/v7.0/drivers/pci/pci.c#L1062-L1083). The December D3cold message therefore leaves open whether a power transition caused the outage or the controller was already unreachable.

Both [Linux 6.8](https://github.com/torvalds/linux/blob/v6.8/drivers/nvme/host/pci.c#L2701-L2711) and [Linux 7.0](https://github.com/torvalds/linux/blob/v7.0/drivers/nvme/host/pci.c#L3338-L3348) disable autonomous power state transitions (APST) for the Samsung 960 EVO on two ASUS boards, the PRIME B350M-A and PRIME Z370-A. That workaround excludes the ODROID. The captured latency limit of 100,000 µs permits APST but cannot tell us which state the SSD occupied at failure.

After recovery, if testing the original SSD, try [`nvme_core.default_ps_max_latency_us=0`](https://github.com/torvalds/linux/blob/v7.0/drivers/nvme/host/core.c#L2668-L2702) for one boot to disable NVMe APST. Keep PCIe link and port settings unchanged to isolate the variable. On [Linux 7.0](https://github.com/torvalds/linux/blob/v7.0/Documentation/admin-guide/kernel-parameters.txt#L4903-L4908), `pcie_aspm=off` preserves the firmware's link settings, so ASPM may remain active. With weeks between failures, a successful boot or build gives little evidence of a fix.

### PCIe observations after imaging

SystemRescue showed 5 GT/s ×4, the expected maximum for this H2+ slot. The SSD advertises 8 GT/s, explaining the speed downgrade label. ASPM L1 was enabled in SystemRescue. Ubuntu may have used different settings. The SSD reported `CorrErr+` with no individual correctable or uncorrectable status bits set in the displayed AER registers. Check [Linux AER logs and counters](https://docs.kernel.org/PCI/pcieaer-howto.html) for details. The flag alone cannot date an event or link it to the outage.

These commands produced the hardware observations.

```sh
cat /sys/class/nvme/nvme0/firmware_rev
lscpu | grep 'Model name'
dmidecode -t bios
lspci -vv -s 01:00.0 | grep -E 'LnkCap:|LnkCtl:|LnkSta:|DevSta:|UESta:|CESta:'
```

## Follow-up and cleanup

- **Backups and recovery image.** Keep the old 960 EVO disconnected until a fresh backup succeeds. Review coverage of the excluded directories before retiring the last independent copy. A cleanup script was prepared for `/mnt/media1/odroid-recovery-20261231/`. It checks the P3 UUID, replacement model, live mounts, image size, loop attachments and file names before deleting only the image, ddrescue maps and filesystem check logs. That would reclaim about 466 GiB. Neither deletion nor a fresh backup was confirmed in the session. The RAM snapshot and temporary database copies disappeared at shutdown.
- **MariaDB maintenance.** Authelia and FreshRSS logged mismatched definitions for `mysql.column_stats` and disabled the event scheduler. Historical logs show related `mysql.event` and scheduler errors as far back as 2025. Investigate the system table versions separately and take database backups before considering [mariadb-upgrade](https://mariadb.com/docs/server/clients-and-utilities/deployment-tools/mariadb-upgrade). No upgrade was performed.
- **Network readiness.** `systemd-networkd-wait-online` exited when it could not connect to `io.systemd.Resolve.Monitor`. The [Ansible playbook](../ansible/playbook.yaml#L64) disables `systemd-resolved` and configures upstream DNS directly. Check the wait service's resolver dependency separately. Ethernet `enp3s0` and Tailscale were routable during verification.
- **If the fault recurs.** Capture the kernel journal, SMART counters, PCIe error counters and workload timing before cycling power. Power management and BIOS settings stayed unchanged during this migration. Another dropout on the 970 EVO would raise suspicion of the board, slot, power adapter or PCIe link. A failure that follows the 960 EVO to a different host would implicate that drive.
