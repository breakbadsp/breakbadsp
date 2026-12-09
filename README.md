<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,55:0b3d2c,100:00e59b&height=190&section=header&text=Sachin%20Pandhare&fontSize=50&fontColor=e6edf3&fontAlignY=36&desc=nanosecond-budget%20systems%20%C2%B7%20measured%20%26%20formally%20proven&descSize=17&descAlignY=58&descColor=9be9c8" alt="Sachin Pandhare — nanosecond-budget systems, measured and formally proven" width="100%">
</p>

<p align="center">
  <a href="https://github.com/breakbadsp">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=2600&pause=900&color=00E59B&center=true&vCenter=true&width=760&lines=low-latency+trading+infra+%C2%B7+io_uring+%C2%B7+FIFO+order+books+%C2%B7+FIX;provable+correctness+%C2%B7+Lean+%C2%B7+TLA%2B+%C2%B7+VSR+%C2%B7+fault+simulation;Linux+observability+%C2%B7+%2Fproc+telemetry+%C2%B7+time-travel+replay;GPU+%26+AI+inference+infra+%C2%B7+C%2B%2B26+%C2%B7+Rust+%C2%B7+CUDA" alt="low-latency trading infra · provable correctness · Linux observability · GPU and AI inference infra">
  </a>
</p>

<p align="center">
  <a href="https://x.com/breakbadsp"><img src="https://img.shields.io/badge/@breakbadsp-000000?style=for-the-badge&logo=x&logoColor=white" alt="X @breakbadsp"></a>
  <a href="https://github.com/breakbadsp?tab=repositories"><img src="https://img.shields.io/badge/repositories-161b22?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
</p>

### `$ whoami`

**I engineer systems where every nanosecond is measured and every invariant is proven — spanning low-latency trading infrastructure, Linux observability, and GPU/AI inference.**

Senior C++ engineer on a sell-side OMS core, writing **C++26**, **Rust**, and **CUDA**. Every flagship repo ships with reproducible benchmarks alongside a formal proof, model check, or deterministic fault simulator.

| Pillar | Focus |
|:--|:--|
| **01 · Trading Infrastructure** | FIFO matching engines, `io_uring` gateways, L2 market data feeds, and native FIX tooling |
| **02 · Provable Correctness** | Lean proofs, TLA+ model checking, Viewstamped Replication, mutation-checked fault simulation, and fuzzing |
| **03 · Linux Observability** | Low-overhead `/proc` thread telemetry, severity-ranked assessments, and time-travel replay |
| **04 · GPU & AI Inference** | CUDA kernels, roofline modeling, KV cache, FlashAttention, PagedAttention, and distributed serving |

<p align="center">
  <img src="assets/numbers.svg" alt="2.39M ops/s over loopback TCP (p99 47 µs, 3.75M ops/s with 8 clients); ~73 ns per command; triangulator collector at 4.08% of a core for 1,000 threads (dashboard p95 0.89 ms); Lean and TLA+ formal verification replayed on C++26 and Rust with mutation-checked fault simulation" width="100%">
</p>

<p align="center">
  <img src="assets/pipeline.svg" alt="Order path: clients → io_uring gateway → SPSC rings → pinned matching engines (Lean + TLA+ verified) → libvsr replication" width="100%">
</p>

---

### ⚡ Flagship systems

<table>
<tr>
<td width="50%" valign="top">

<h3><a href="https://github.com/breakbadsp/modern_exchng_cpp">modern_exchng_cpp</a></h3>
`C++26` `io_uring` `SPSC` `Lean` `TLA+` `contracts`

A complete exchange: FIFO limit order book, busy-polling **`io_uring`** gateway, one **pinned engine thread per core** fed by SPSC rings, fixed-capacity zero-alloc pools, a **Level 2 market data feed**, and libvsr cluster replication.

**USP:** **Lean proofs + TLA+ models** replayed directly against the C++26 implementation, C++26 `-fcontracts` kept active in `-O3` builds, plus a browser **7-replica fault-tolerance game**. **2.39M ops/s** · p99 **47 µs** over TCP ([docs](https://github.com/breakbadsp/modern_exchng_cpp/blob/master/docs/performance.md)).

</td>
<td width="50%" valign="top">

<h3><a href="https://github.com/breakbadsp/libvsr">libvsr</a></h3>
`C++23` `consensus` `TLA+` `fault simulation` `libFuzzer`

A generic **Viewstamped Replication** library inspired by TigerBeetle. Keeps a deterministic state machine identical across machines and survives crashes and power loss. Apps supply three hooks (execute, snapshot, restore); libvsr replicates opaque bytes.

**USP:** **Mutation-checked deterministic simulator** (packet loss, reordering, torn writes, clock skew), a **TLA+ view-change spec**, Clang decoder fuzzing, and a pluggable host-app simulation interface.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3><a href="https://github.com/breakbadsp/triangulator">triangulator</a></h3>
`C++23` `TypeScript` `/proc` `UDP` `SQLite`

See what **every thread** of your Linux processes is doing, live or recorded: CPU demand, wait channels, memory, I/O, and sockets. A **multi-target** C++ `/proc` sampler streams UDP to a C++ collector storing SQLite day files with **severity-ranked assessments** and **time-travel replay**.

**USP:** Rewriting the collector from Python to C++ cut CPU from **32.2% → 4.08%** of a core at 1,000 threads and dashboard p95 from **78.8 ms → 0.89 ms**; ~160k thread records/s sampler benchmark lab, partial-tick packet-loss recovery, and EL8/EL9 releases.

</td>
<td width="50%" valign="top">

<h3><a href="https://github.com/breakbadsp/FIXTester">FIXTester</a></h3>
`Rust` `egui` `FIX 4.2–4.4` `SQLite` `TLA+`

Native Linux desktop FIX initiator and acceptor over TCP: up to 8 concurrent sessions, multileg orders (`35=AB`), per-rule acceptor auto-ack/reject/partial/full-fill automation, and searchable 7-day history with bounded WAL/storage quotas.

**USP:** Single self-contained binary with zero external server or database required, **TLA+-verified** send durability and session recovery, wire-fuzzed decoders, and verified down to **AlmaLinux 8 (glibc 2.28)**.

</td>
</tr>
</table>

### 🚀 GPU / AI inference, tooling & engineering craft

<table>
<tr>
<td width="50%" valign="top">

<h3><a href="https://github.com/breakbadsp/SystemsInfra">SystemsInfra</a></h3>
`CUDA` `C++` `Rust` `AI inference` `HFT`

Public 13-week GPU-first engineering roadmap and lab workspace bridging **trading/HFT infrastructure**, **AI inference infrastructure** (CUDA kernels, roofline modeling, KV cache, FlashAttention, PagedAttention, NCCL), and the shared OS/hardware core.

**USP:** Applies the same evidence discipline from trading systems—reproducible workloads, invariants first, and fault-mode testing on every lab.

</td>
<td width="50%" valign="top">

<h3><a href="https://github.com/breakbadsp/ai-assets">ai-assets</a></h3>
`TypeScript` `C++ skills` `perf skills` `KaizenFlow`

Curated AI coding guidance and reusable playbooks: 16 modular `cpp-*` coding standard skills, step-by-step `perf-*` optimization skills, formal-verification skills, the **KaizenFlow** review workflow, and the `samwise` codebase gardener.

**USP:** Codifies systems-engineering rigor (data layout, false sharing, profiling, TLA+) into repeatable agent workflows.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3><a href="https://github.com/breakbadsp/spx">spx</a></h3>
`Rust` `cargo workspace` `FIFO matching`

A low-latency stock exchange in Rust split into separate crates for the **matching engine**, order server, wire message types, and concurrency primitives, with per-symbol price-time order books.

**USP:** Modular Rust workspace pairing memory-safe ownership with strict price-time matching semantics.

</td>
<td width="50%" valign="top">

<h3><a href="https://github.com/breakbadsp/MktDataAggregator">MktDataAggregator</a></h3>
`C++` `mmap` `k-way merge` `100+ GB`

Merges ~10,000 per-symbol market-data files (100+ GB) into one time-ordered tape for backtesting using a chunked, memory-mapped **k-way merge** under OS file-handle limits.

**USP:** Deterministic symbol tie-breaking on equal timestamps with tunable max-open-files, buffer sizes, and worker threads.

</td>
</tr>
</table>

### 🧵 Concurrency & systems primitives

| Project | What it is | Under the hood |
|:--|:--|:--|
| **[sp](https://github.com/breakbadsp/sp)** | Zero-dependency C++26 STL reimplementation | lock-free MPSC queue, spinlock, latch, bounded channel, object & memory pools, linear-probing hash set, `shared_ptr` |
| **[spmalloc](https://github.com/breakbadsp/spmalloc)** | A `malloc`/`free`/`realloc` of my own | `sbrk` heap, block splitting & coalescing, `LD_PRELOAD`-able `.so` |
| **[1brc](https://github.com/breakbadsp/1brc)** | One Billion Row Challenge in C++23 | `mmap` zero-copy input, core-pinned threads, per-thread FNV-1a open-addressing maps |
| **[rust_mpsc_queue](https://github.com/breakbadsp/rust_mpsc_queue)** · **[rust_mpmc_queue](https://github.com/breakbadsp/rust_mpmc_queue)** | Channels in Rust studying MPSC vs MPMC contention | `Arc<Mutex>` + `Condvar`, receiver-side batching |
| **[ping_pong_server](https://github.com/breakbadsp/ping_pong_server)** | Minimal Rust TCP round-trip harness | `std::net`, buffered I/O |

---

### 🛠️ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,rust,c,linux,cmake,sqlite,python,ts,git&theme=dark&perline=9" alt="C++, Rust, C, Linux, CMake, SQLite, Python, TypeScript, Git">
</p>

<p align="center">
  <code>io_uring</code> · <code>TLA+</code> · <code>Lean</code> · <code>CUDA</code> · <code>SQLite</code> · <code>egui</code> · <code>lock-free queues</code> · <code>cache-line layout</code> · <code>CPU pinning</code> · <code>mmap</code> · <code>custom allocators</code> · <code>perf / Nsight</code> · <code>ASan / UBSan</code> · <code>fuzzing</code> · <code>deterministic simulation</code>
</p>

### 📈 Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=breakbadsp&theme=github-dark-blue&hide_border=true&background=0D1117&stroke=30363D&ring=00E59B&fire=00E59B&currStreakNum=00E59B&currStreakLabel=00E59B&sideNums=E6EDF3&sideLabels=8B949E&dates=6E7681&disable_animations=true" alt="GitHub streak for breakbadsp" height="170">
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=breakbadsp&bg_color=0d1117&color=8b949e&line=00e59b&point=e6edf3&area=true&area_color=00e59b&hide_border=true&custom_title=Contributions%20(last%2030%20days)" alt="Contribution graph for breakbadsp" width="100%">
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00e59b,45:0b3d2c,100:0d1117&height=110&section=footer" alt="" width="100%">
</p>
