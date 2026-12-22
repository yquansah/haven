# Learnings

Grouped by date, newest first.

---

## 2026-12-22 — Out-of-band management (BMC, IPMI, Redfish) and data center firewalls

- **A BMC (Baseboard Management Controller) is a small, separate computer on the server's motherboard.** It has its own firmware, network interface and users, and runs on standby power, so it works when the OS is hung, missing or powered off. Vendor versions include iDRAC (Dell) and iLO (HPE); OpenBMC is an open source BMC firmware stack.
- **IPMI and Redfish are protocols for talking to the BMC.** IPMI is the older one: binary, using UDP 623 over LAN and a host interface locally. In IPMI 2.0 the BMC returns a password-derived code before the client has authenticated, which can be cracked offline. Redfish is REST/JSON over HTTPS and also models firmware, BIOS and GPUs. Prefer Redfish for new automation; `ipmitool` is still handy for quick power and console work.
- **Common tasks:** power control, setting PXE boot for provisioning, serial console, sensors, the hardware event log (ECC, PSU, thermal), firmware and BIOS updates, and mounting an ISO remotely.
- **The DGX H100 SuperPOD design gives each node four separate networks** (other DGX designs combine some): out-of-band (OOB), in-band management (SSH, PXE, Kubernetes/Slurm), storage, and compute (GPU to GPU). There, the OOB link is one 1GbE RJ45 cable from the BMC port to an SN2201 switch. The OOB network also reaches switch management ports, storage and PDUs.
- **Make OOB redundant above the server first.** Most servers have only one BMC port, which a second access switch can't protect, though splitting servers across two switches roughly halves how many become unreachable when one fails, at the cost of another switch, uplinks and rack space. A failed cable loses management of one server; a failed OOB uplink, router or WAN path loses a rack or the whole site. Prioritise dual uplinks, a redundant OOB router/firewall and an independent WAN path (LTE works); a spare switch on site is often enough where someone can swap it quickly.
- **Losing OOB usually leaves running workloads alone,** but takes away remote power, console and BMC telemetry, and can block safe failover if HA fencing uses BMCs. A fallback such as switched PDUs must be reachable by a path other than the same OOB network, and must control every power feed of the server. How much redundancy to buy depends mostly on how quickly someone can reach the rack.
- **OOB must not depend on production,** including its DNS, VPN, authentication and firewall. Otherwise one outage takes out both. Monitor BMC reachability too, because OOB failures are silent until you need it.
- **BMC access is effectively physical access.** Put it on an isolated network behind a VPN or bastion, and change default credentials. Watch for shared-NIC mode (often NCSI), which can put BMC traffic on a host-facing port, sometimes as a silent failover.
- **Leaf switches uplink to spines, not firewalls.** Firewalls sit where traffic crosses a trust boundary, usually as an HA pair attached to border leaves. In a small deployment, rack switches may connect straight to the firewall pair, which limits inter-VLAN traffic only if it routes that traffic (is the gateway); the switches may route it instead.
- **Keep stateful firewalls out of the leaf-spine path.** They cost far more per Gb/s than switches, and ECMP can send the two directions of a flow through different firewalls, which can drop it. For traffic inside the fabric, use VRFs and switch ACLs, then host firewalls, NetworkPolicies or DPUs.
- **Firewall by network:** in-band/internet edge yes, OOB yes (its own small one), storage usually not inline, compute fabric no. RDMA bypasses the host kernel, so iptables generally doesn't see it; isolate it physically or with InfiniBand partition keys.
- **Size firewalls for throughput with inspection turned on,** which is well below the headline number, and so that one unit can carry the full load. Give bulk dataset transfers a separate path. Rack the OOB network and firewall first, since provisioning often depends on them.
- **Recover a hung BMC with `ipmitool mc reset cold`,** which restarts it. If the BMC is off the network, run this on the affected host (needs root and a working local IPMI interface). It drops management sessions and normally leaves the host running. Never run it during a firmware update.
- **Diagnose with:** `ipmitool -I lanplus -H <bmc> -U <user> -E` plus `chassis power status`, `sdr elist` (sensors), `sel elist` (event log) or `sol activate` (console), and `curl --cacert <ca.pem> -u <user> https://<bmc>/redfish/v1/Systems` (many BMCs ship self-signed certs, so trust that cert or install a CA-signed one).

---

## 2026-12-20 — Paging, the TLB, huge pages, and page faults

- **A page is the unit of mapping, not of addressing.** Memory is still byte-addressable. The page is the granularity at which virtual memory maps to physical memory, and at which the kernel sets protection (read/write/execute), allocates, and swaps. Sizes: 4 KB on x86-64 (the usual Linux server case), 8 KB on SPARC, and 4/16/64 KB on Arm64 (16 KB on Apple Silicon). Check with `getconf PAGESIZE`.
- **Every virtual address goes through the MMU,** from user space and the kernel alike. The TLB is the MMU's cache of translations, and lookup runs alongside the L1 cache lookup, so a hit costs almost nothing.
- **A TLB miss is handled by hardware, not the OS.** On x86 a hardware page walker reads the 4-level (5 on newer CPUs) page tables, which costs tens to hundreds of cycles depending on whether the page-table entries are in the CPU caches. The OS gets involved only if the walk finds no valid entry, and that is a page fault.
- **TLB reach = entries × page size.** About 1.5–2K second-level TLB entries × 4 KB is only about 6–8 MB. Hit rates are normally above 99%. They drop when the working set is much larger than the reach *and* is accessed randomly: databases, large JVM heaps, in-memory caches (Redis, memcached), and graph or ML workloads. A large sequential scan misses only once per page, which is predictable and cheap next to the data transfer.
- **Huge pages (2 MB / 1 GB on x86) increase TLB reach by 512× or more** and shorten page walks. They aren't a free win, so measure before and after. There are two ways to get them:
  - **Transparent Huge Pages (THP):** the kernel builds them automatically, but compaction and `khugepaged` can cause latency spikes and make programs use more memory than they need. Several databases, Redis among them, recommend THP `never` or `madvise`.
  - **Explicit huge pages** (`hugetlbfs`, `vm.nr_hugepages`): reserved in advance and predictable. Databases and DPDK use them.
- **A page fault means the MMU couldn't complete a translation:** the page-table entry is missing, or the access breaks the page's permissions. Faults are normal and constant, not errors.
- **Keep the two layers apart: virtual address space vs. physical backing.** `malloc` and `mmap` create regions of virtual address space (VMAs) with no RAM behind them. Linux allocates physical pages lazily, on the first touch of each page (demand paging). That's why VSZ is usually much larger than RSS.
- **There are three kinds of fault:**
  - **Minor (soft), microseconds:** the page is valid and needs no disk I/O. Examples: first touch of new memory, a file page already in the page cache, or a write to a copy-on-write page after `fork`.
  - **Major (hard):** the data must come from disk, either a swap-in or a file page not in the cache. That takes milliseconds on HDD, or tens to hundreds of µs on NVMe.
  - **Invalid:** the address is in no VMA, or the access is forbidden. The result is `SIGSEGV`.
- **The states a virtual page can be in:** not in the address space (touching it causes a segfault), in the address space but never touched (no physical page yet), resident in RAM, swapped out, or file-backed and evicted. A swapped-out page isn't "mapped to swap": its page-table entry is marked not-present and records where the page lives in swap, and touching it causes a major fault.
- **Swap holds only anonymous memory** (heap, stack, private writable mappings). File-backed pages (mmap'd files, program code) never go to swap. Clean ones are dropped and read back from the file later.
- **Diagnose with:** `perf stat -e page-faults,minor-faults,major-faults,dTLB-loads,dTLB-load-misses`, `ps -o pid,vsz,rss,min_flt,maj_flt -p <pid>`, `sar -B` (majflt/s), `vmstat 1` (si/so), `grep -i huge /proc/meminfo`, and `/sys/kernel/mm/transparent_hugepage/enabled`. A high rate of major faults or nonzero si/so usually means memory pressure. A high rate of minor faults usually just means heavy allocation or forking.

---

## 2026-12-10 — CPU width, bitness, and threads vs. cores

- **Throughput = IPC × clock.** Issue width (4/6/8-wide) caps IPC, and the narrowest pipeline stage sets the cap. Real code runs at 1–2 IPC on 4–8-wide cores.
- **Width goes unused** because of dependency chains, cache misses (the reorder buffer fills during a DRAM stall), branch mispredicts (a wider core loses more slots per flush), and contention for execution ports. Wide cores need large reorder buffers to find independent work.
- **To saturate a unit, keep latency × ports independent operations in flight.** For example, an FMA with 4-cycle latency on 2 ports needs 8 independent accumulators. One accumulator chain runs up to 8× slower on the same hardware.
- **Wider cores cost more than they gain.** Rename, register-file and bypass logic grow roughly quadratically with width. x86's variable-length encoding makes wide decode hard, so x86 cores rely on µop caches. Arm64's fixed 4-byte instructions make wide decode cheap.
- **SIMD width is work per instruction, not instructions per cycle.** It only helps code that vectorizes, and memory bandwidth limits it sooner.
- **Diagnose with `perf stat` (IPC) and `perf stat --topdown`.** If the core is backend- or memory-bound, a wider core won't help; improve data locality instead.
- **32-bit vs. 64-bit is register and pointer size,** not issue width or instruction size. Arm64 instructions are still 4 bytes.
- **64-bit gains:** an address space beyond 4 GiB (2–3 GiB usable per process on 32-bit) and 64-bit math in one instruction. Most of x86-64's speedup came from what shipped with it: 16 general-purpose registers instead of 8, arguments passed in registers, guaranteed SSE2, and RIP-relative addressing.
- **64-bit cost:** 8-byte pointers make pointer-heavy data structures bigger, which means more cache misses. The JVM's compressed oops avoid this only for heaps under about 32 GB, so a 33 GB heap can be slower than a 31 GB one. Keep `-Xmx` at about 31 GB or less.
- **Cores vs. hardware threads.** A core is a full set of execution hardware: pipeline, execution units and private L1/L2 cache. A hardware thread (SMT/Hyper-Threading) is a second copy of only the architectural state (registers, program counter) on the same core. The OS sees each thread as a CPU (`nproc`, `lscpu` shows "Thread(s) per core: 2").
- **SMT fills idle slots; it doesn't double throughput.** When one thread stalls on memory or a mispredict, the other uses the empty issue slots. That's typically worth +10–30% on stall-heavy code and ~0% (or a loss) on code that already saturates the core. Siblings share caches and ports, so they can slow each other down.
- **In practice,** 2 vCPUs on most clouds are one physical core (two SMT siblings). Kubernetes CPU limits count hardware threads. Latency-sensitive or HPC jobs often disable SMT or pin to whole cores (CPU manager `static` + `full-pcpus-only`). Shared cores also leak data between siblings (L1TF, MDS), which is why some multi-tenant hosts turn SMT off.

---

## 2026-12-07 — GPU cluster RDMA fabric design

- **Downlinks = nodes × NICs per node.** 16 B300 nodes need 128 x 800G. Splitting each port into 2x400G doubles the port count and halves the speed per port.
- **Non-blocking** means every NIC can send at full speed at once, to any destination. A single switch always can. Between switches, it holds only when ports facing nodes ≤ ports facing other switches (32/32 on a 64-port leaf).
- **Spines provide reachability, not non-blocking.** The 1:1 down/up ratio on each leaf is what makes the fabric non-blocking.
- **Rail-only** (no spines): over the network, GPU *n* only reaches GPU *n* on other nodes, or its rail group. NCCL crosses rails by hopping over NVLink inside the node first (PXN), but traffic that doesn't go through NCCL (KV transfer, storage) has no path between rail groups.
- **A direct link between two switches** works without a spine, but its ports come out of node capacity. It's non-blocking only at a 50/50 split; anything less is oversubscribed (e.g. 48 down / 16 across = 3:1).
- **Single large switch** (e.g. a 144-port Q3400 on InfiniBand): any-to-any in one hop with the fewest optics, but the whole fabric is one failure domain and growth stops at the port count.
- **In practice, clusters are built for any GPU to any GPU** (rail-optimized leaf-spine). Rail-only only fits fixed, NCCL-only, single-tenant workloads.
- **Inference rarely needs the cross-node fabric,** since most models fit on one node. The exceptions are prefill and decode running on different nodes (keep each pair in the same fabric) and mixture-of-experts models spread across nodes.
