# Vladimir Galunshchikov (soyayaos)

Software architect and systems engineer building and running production systems since 2000.

I publish open-source tools, reproducible benchmarks, and technical notes covering Go and Zig services, AI agent and MCP workflows, local LLM inference, Linux infrastructure, and formal verification in Lean 4.

## Selected public work

- [pcodec.zig](https://github.com/speed-this-ship-up/pcodec.zig) is an independent Zig implementation of the `pco` lossless numerical compression format with a CLI, C ABI library, and ClickHouse `PCO` codec integration. Verified wire-compatible with Rust `pco 1.1.0` across 323 differential checks (+115% single-core x86-64 compression, +88% write and +116% merge throughput on 20M ClickHouse MergeTree rows), backed by 7,303 lines of Lean 4 proofs (254 theorems, 0 `sorry`).
- [PQC Migration Checklist](https://soyayaos.com/26/12/3/pqc-migration-checklist.html) walks through 9 sections and 37 items for post-quantum cryptography rollouts: CBOM inventory, OpenSSL 3.5+, hybrid TLS 1.3 (`X25519MLKEM768`), OpenSSH 10+, `ML-DSA-65` JWT header sizing, and Go and Zig implementation notes.
- [kvmpet](https://soyayaos.com/26/11/24/kvmpet.html) is a 29 KB static, libc-free Zig binary that runs as `PID 1` inside a bare KVM virtual machine.
- [fakesteak.js](https://github.com/speed-this-ship-up/fakesteak.js) is a zero-dependency TypeScript browser screensaver (~8.6 KB gzipped, CC0) porting `domsson/fakesteak` with a 16-bit packed `Uint16Array` simulation, zero idle DOM/GPU allocation, and an automatic WebGPU, WebGL2/WebGL1, Canvas 2D, and CSS compositor fallback pipeline.
- Additional repositories and mirrors live on my self-hosted Forgejo instance at [press-any-key-to-continue.soyayaos.com/soyayaos](https://press-any-key-to-continue.soyayaos.com/soyayaos), including `vllm-inkling-2-mini` (vLLM setups for x86-64 and NVIDIA Jetson Thor) and `xfce-browsers-plugin`.

## Links

[soyayaos.com](https://soyayaos.com/) · [LinkedIn](https://www.linkedin.com/in/soyayaos/) · [X](https://x.com/soyayaos) · `soyayaos@gmail.com`
