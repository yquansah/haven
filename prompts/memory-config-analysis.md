Assess the static memory configuration of a Linux machine and report what you find. "Static" means how the machine is built and configured, not how it performs under load.

If you can run commands on the machine, collect the facts yourself. If you can't, give me one read-only shell script that gathers everything listed below, then wait for me to paste its output.

## Rules

- Stay read-only. Don't change settings, load modules, install packages, reboot, or run benchmarks. Recommend changes instead of making them.
- Try without root first. If something needs root, tell me what it would add and ask before using sudo.
- Label every answer as **measured** (read from this machine), **inferred** (deduced from something measured), **looked up** (vendor spec or web), or **unknown**. Never fill a gap with a typical value.
- A source that is missing or unreadable is unknown. It doesn't mean zero or disabled.
- Leave out serial numbers, asset tags and hostnames.

## First, check the context

Find out whether this is bare metal, a VM or a container (`systemd-detect-virt --vm` and `--container`; without that tool, look for the `hypervisor` CPU flag, `/.dockerenv` or `/run/.containerenv`).

- **VM:** DIMMs, channels, sockets and NUMA nodes are what the hypervisor presents. Report them as the guest's view.
- **Container:** `/proc/meminfo` and most sysctls describe the host, while cgroup limits describe the container. Report both.

## Questions

### 1. How much memory is there in total?

Report three figures and explain the gaps between them:

- **Installed:** the sum of the DIMM sizes. Use `dmidecode -t 16 -t 17` as root, or `udevadm info /sys/devices/virtual/dmi/id`, which often has the same data as `MEMORY_DEVICE_*` without root.
- **Given to the kernel:** the number of online blocks in `/sys/devices/system/memory/memory*/state` × `block_size_bytes` (hexadecimal). Less than installed usually means firmware reservations or an integrated GPU carve-out.
- **Usable:** `MemTotal` in `/proc/meminfo`. The kernel's own reservations, `crashkernel=` and `mem=` lower it.

### 2. How fast is main memory, and is it the fastest on the market?

Take the type, rated speed and configured speed from the same DIMM data. Compare the **configured** speed at three levels:

- **The modules:** configured below rated means the CPU, the number of DIMMs per channel, or a BIOS profile (XMP/EXPO) is holding it back.
- **The platform:** the CPU's maximum supported speed, from the vendor's spec page.
- **The market:** search the web, because your training data may be out of date. If you can't search, say so and give the date your knowledge ends. Compare within the same class (server, desktop, laptop), and separate shipping products from announcements and overclocking records. Cite sources.

Use MT/s, not MHz. Also give theoretical peak bandwidth in GB/s: populated 64-bit channels × MT/s × 8 / 1000.

### 3. Is the architecture NUMA or UMA?

Read `/sys/devices/system/node/` (`online`, `has_memory`, and each node's `meminfo`, `cpulist` and `distance`).

- One node with memory means the OS sees UMA. On a multi-socket machine, say "presented as UMA", because BIOS node interleaving can hide real NUMA.
- Several nodes with memory means NUMA. Give the distance matrix. Distances are relative (10 is local), not nanoseconds.
- Several nodes on one socket means sub-NUMA clustering (Intel SNC, AMD NPS).
- A node with memory but no CPUs is memory-only, such as CXL or HBM.

### 4. Is the operating system NUMA-aware, and does it provide NUMA tunables?

Check `CONFIG_NUMA` and `CONFIG_NUMA_BALANCING` in `/boot/config-$(uname -r)` or `/proc/config.gz`. Then report `kernel.numa_balancing`, `vm.zone_reclaim_mode`, `/sys/kernel/mm/numa/demotion_enabled`, `/sys/kernel/mm/mempolicy/weighted_interleave/`, and whether `numactl` is installed. The kernel leaves balancing off on a single-node machine, so that isn't a misconfiguration.

### 5. Is memory attached to one socket or split across sockets?

Map each node to a socket through `/sys/devices/system/node/node*/cpu*/topology/physical_package_id`, then check it against the DIMM locators (`P0`, `CPU1`, ...). Give the memory per socket. Flag uneven amounts, or a socket with none.

### 6. How many memory buses (channels) are present?

Count the distinct populated channels from the DIMM bank locators. Look up the CPU's channel count and multiply by the number of sockets. Flag empty or unevenly filled channels.

- Locators are free text from the board vendor. If they don't name channels, label the count inferred.
- Two DIMMs can share a channel, so the DIMM count is not the channel count.
- Count a DDR5 DIMM's two 32-bit subchannels as one 64-bit channel. LPDDR channels are narrower, so compare total bus width.

### 7. What are the number and size of the CPU caches and the TLB?

- **Caches:** use `lscpu -C`. Give the size per instance, the number of instances and the total for each level.
- **TLB:** look for `Last level iTLB` and `Last level dTLB` in the kernel boot log (`journalctl -k -b` or `dmesg`), and use `cpuid -1` if it is installed. Give entries by page size, and the reach (entries × page size). The boot log covers only the last level, and a 0 there means "not reported". On AMD, `TLB size` in `/proc/cpuinfo` is the L2 data and instruction 4K entries added together.

### 8. What are the BIOS settings?

Give the BIOS vendor, version and date from `/sys/class/dmi/id/`. The OS usually can't read the settings themselves:

- Check `/sys/class/firmware-attributes/*/attributes/*/current_value`, which some Dell, Lenovo and HP systems provide.
- Otherwise, infer what shows through its effects: SMT, boost, memory speed profile, sub-NUMA clustering, IOMMU, GPU carve-out.
- For the rest, tell me where to look: the BMC on a server (Redfish `/redfish/v1/Systems/<id>/Bios`; ask me before using credentials), or the BIOS setup screen. Don't decode raw EFI `Setup` variables, because their layout is undocumented.

### 9. Are large pages configured and used?

Treat these as two mechanisms, and separate configured from in use:

- **Reserved (hugetlbfs):** read `/sys/kernel/mm/hugepages/*/` for every page size, and the per-node counts. In use = total − free. Reserved pages that nobody uses are lost to everything else.
- **Transparent huge pages:** the bracketed value in `/sys/kernel/mm/transparent_hugepage/enabled` is the policy. Current use is `AnonHugePages`, `ShmemHugePages` and `FileHugePages` in `/proc/meminfo`. The `thp_*` counters in `/proc/vmstat` are totals since boot.

`DirectMap2M` and `DirectMap1G` are the kernel's own mapping, not application use.

### 10. Is overcommit available and configured?

Read `vm.overcommit_memory`, `vm.overcommit_ratio` and `vm.overcommit_kbytes`, plus `CommitLimit` and `Committed_AS`. Mode 0 is heuristic (the default), 1 always allows, and 2 enforces `CommitLimit`. The limit has no effect in modes 0 and 1.

### 11. What other system memory tunables are in use?

Cover swap devices and `vm.swappiness`, dirty page thresholds, `vm.min_free_kbytes` and watermarks, `vm.max_map_count`, shared memory limits, zswap, KSM and MGLRU. Report the values that differ from the kernel default or are set in `/etc/sysctl.conf` or a `sysctl.d` directory, and check that configured values match the running ones. Don't list every default.

### 12. Are there any software-imposed memory limits?

Work from the outside in:

- **Kernel parameters:** `mem=` and similar in `/proc/cmdline`.
- **cgroups:** check the current process's cgroup and every ancestor, because the lowest `memory.max` wins. Then scan `/sys/fs/cgroup` for other groups with limits. `memory.max` triggers the OOM killer, `memory.high` throttles, and `memory.low` and `memory.min` are protections, not limits. A `memory.swap.max` of 0 means no swap for that group. Also check `cpuset.mems`. On cgroup v1, the file is `memory.limit_in_bytes`.
- **rlimits:** `/proc/self/limits` and `/etc/security/limits.conf` or `limits.d`. These cover only your own session. For a specific service, read `/proc/<pid>/limits`.
- **Userspace OOM killers:** whether `systemd-oomd` or `earlyoom` is running.

## Report

1. **Summary:** two or three sentences on what this machine is and what matters most.
2. **Answers:** a table with one row per question: the answer, and its label (measured, inferred, looked up or unknown).
3. **Findings:** real issues only, each with its evidence, impact and recommended change. A default value isn't an issue by itself. If there are none, say so.
4. **Gaps:** what you couldn't determine, and exactly what would settle it.
