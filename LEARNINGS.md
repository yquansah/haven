# Learnings

Grouped by date, newest first.

---

## 2026-12-11 — Hardware events and `perf`

- **The PMU counts micro-architectural events in hardware** at almost no cost to the program. Each core has a few fixed counters (instructions, cycles, ref-cycles) and 4–8 programmable ones, which are split between threads when SMT is on. The CPU supports hundreds of events but can only count as many at once as it has counters.
- **Hardware events** (`cycles`, `instructions`, `branch-misses`, `cache-misses`) are generic names that the kernel maps to each CPU's own event codes. `cache-misses` usually means **last-level cache (LLC)** misses, not L1; check with `perf list -v`.
- **Hardware cache events** are built from cache × operation × result, e.g. `L1-dcache-load-misses`, `LLC-load-misses`, `dTLB-load-misses`. Not every combination exists, and perf prints `<not supported>` for those.
- **The generic names cover only a small subset.** Use vendor-named events (`mem_load_retired.l3_miss`, `perf list pmu`) or raw codes (`cpu/event=0xNN,umask=0xNN/`) for the rest. Software events (`page-faults`, `context-switches`) and tracepoints are kernel counters, not PMU counters.
- **`perf stat` counts totals; `perf record` samples.** Sampling interrupts every N events and records where the code was. Add `:pp` for precise attribution (PEBS on Intel, IBS on AMD); without it, the sample can land a few instructions after the real cause (skid).
- **Multiplexing:** request more events than there are counters and the kernel takes turns and scales the counts up. A `(66.67%)` in the output means the event was counted 67% of the time, so the number is an estimate. Put events you'll compute a ratio from in a group (`-e '{cycles,instructions}'`) so they're counted at the same time.
- **Many cloud VMs don't expose the PMU** (hardware events show `<not supported>`). Containers need `CAP_PERFMON` and a permissive `kernel.perf_event_paranoid` on the host.
- **Starting points:** `perf stat -d` (IPC plus L1/LLC misses), `perf stat --topdown` (where issue slots go), and `perf record -e LLC-load-misses:pp` (which code causes the misses).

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
