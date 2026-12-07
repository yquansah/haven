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
