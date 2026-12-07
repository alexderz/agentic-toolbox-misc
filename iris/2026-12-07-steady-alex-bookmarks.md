# Steady_Alex bookmarks, 2026-12-07

Account @Steady_Alex (default X connector, id 2093905271701590017). Folders: Keep an eye on this, For Workbench, Moodils, Cool tech to try, tech updates, TL;DR?, Memes, Cyber. Times are America/Chicago (CST, UTC-6).

## Morning run (~7:50am CT)

1 new bookmark, 0 memes.

### Keep an eye on this

**RDMA-anywhere v0.2.0 (@nb4ld, Nicolas)**
- Post: https://x.com/nb4ld/status/2129910588331766159 (Dec 7 2026, 6:07am CT)
- What: unified RDMA stack across Linux (x86-64) and macOS (arm64, Apple silicon): standard libibverbs, librdmacm and libfabric APIs over a shared transport engine (rdmany) and pluggable PHY drivers. Links machines over Thunderbolt 4/5 or USB4 host-to-host cables (rated data cable required). Works with MPI (Open MPI, MPICH), MLX and exo via JACCL, llama.cpp RPC, rdma-core tools. Post: under 3 us latency, Linux and Mac M1 to M6 mixed. README v0.2.0 is experimental (both ends must run the same release; wire format may change). README figures (0.2.0, 2026-12-07): two Mac mini M1 2.6-3.7 us one-way (8 B), 4.73 GB/s one cable, 7.43 GB/s MPI / 7.77 GB/s verbs over two cables; MacBook Pro M5 Max to AMD USB4 Linux 3.2-5.1 us, about 2.5-2.7 GB/s; AMD USB4 to Intel TB4 Linux 3.6-4.5 us, 1.3-3.1 GB/s. Linux needs a self-built kernel module (tested Debian 13 kernel 6.12, Ubuntu 26.04 kernel 7.0) and matching rdma-core build; macOS needs a self-built kext (README: SIP disabled, dedicated Apple silicon Macs; tested macOS 26.3 and 26.4; Intel Macs unsupported).
- Repo: https://github.com/nbald/rdma-anywhere (0 stars at fetch; no LICENSE file at repo root found; no releases listed). Docs: docs/install-linux.md, docs/install-macos.md, benchmarks/README.md in repo.
