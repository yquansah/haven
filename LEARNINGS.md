# Learnings

Grouped by date, newest first.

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
- **Dual plane = two identical, fully separate fabrics.** Each GPU's 800G ConnectX-8 SuperNIC is split into 2x400G. One link goes to a leaf in Plane A, the other to a leaf in Plane B, so each GPU has 2 switch connections. The planes never connect to each other.
- **The GPU sees one 800G NIC.** The SuperNIC handles everything else in hardware: it spreads traffic about 50/50 across the planes, tracks the health of each one, and fails over.
- **Losing a plane costs bandwidth, not connectivity.** The impact is linear: a whole plane down leaves each GPU at 400G instead of 800G.
- **Both planes connect to the same GPUs.** Each plane takes 1024 x 400G interfaces, which is 1024 GPUs in total (not 2048), with **2048 NIC-to-switch cables**.
- **Scalable unit (SU) = 4 nodes = 32 GPUs = 64 x 400G links** (32 per plane). The RA grows in 4-node steps. Published sizes are 32, 64 and 128 nodes (256, 512 and 1024 GPUs), so the maximum is 32 SUs.
- **Why two planes:** twice the bandwidth and fault isolation, with each plane only needing to reach 1024 endpoints. A single combined fabric would need 2048 ports and possibly another switch tier.
