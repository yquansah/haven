# Learnings

Grouped by date, newest first.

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
