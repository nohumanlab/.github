# NoHuman Lab

> *We do not predict the future. We author it.*

**[NoHuman Lab](https://nohumanlab.com)** is an independent AI systems, GPU kernel, and formal verification research lab based in Bangkok, Thailand—engineering **Bounded Recursive Self-Improvement** locked behind bare-metal silicon telemetry and `Lean 4 (--trust=0)` proofs.

---

### Published Research Dossiers (Bilingual EN / TH)

Browse the full archive at **[nohumanlab.com/posts/](https://nohumanlab.com/posts/)** ([คลังวิจัยภาษาไทย](https://nohumanlab.com/th/posts/)) or fetch our machine-readable corpus at **[llms.txt](https://nohumanlab.com/llms.txt)**:

- **Dossier `#2026-03`:** [Stopping Lean 4 Proof Hacking: Inside Our 7-Stage Pure-Rust `--trust=0` Verifier](https://nohumanlab.com/posts/2026-12-03-lean4-trust-zero-7-stage-verifier/) ([TH](https://nohumanlab.com/posts/2026-12-03-lean4-trust-zero-7-stage-verifier-th/)) — `10/10` soundness red-team exploits blocked (`7/10` in `<1 ms`), `24/24` suites verified (`955 ms` median).
- **Dossier `#2026-02`:** [Breaking `1.01 PF/s` on Hopper SM90 NVFP4 MoE & Fixing E4M3FN Sink Crushing](https://nohumanlab.com/posts/2026-12-03-hopper-sm90-nvfp4-moe-1pfs/) ([TH](https://nohumanlab.com/posts/2026-12-03-hopper-sm90-nvfp4-moe-1pfs-th/)) — `1,009.9 TFLOP/s` (`3.95×` Marlin, `0/45` PTXAS spills) on `1× NVIDIA H200 SXM`.
- **Dossier `#2026-01`:** [Catching a `+28%` H100 → `-12.5%` H200 Trap for `$0.14`](https://nohumanlab.com/posts/2026-11-24-bounded-rsi-h100-to-h200-trap/) ([TH](https://nohumanlab.com/posts/2026-11-24-bounded-rsi-h100-to-h200-trap-th/)) — Split-trust clean-room verification and `-39.0%` scratch VRAM recovery.

---

### Core Engineering Pillars

1. **Pure-Rust Verification & Systems (`#![forbid(unsafe_code)]`):** Zero-unsafe verification cartridges, `clippy -D warnings`, cryptographic SHA-256 reproducibility, and `Lean 4.36 (--trust=0)` kernel replay.
2. **Hopper `SM90` GPU Kernel & Inference Lab:** Hardware-grounded CUDA / Triton research verified end-to-end on bare `H100` / `H200` silicon (`0/45` spills, real-weight perplexity gates).
3. **Zero False-Green Discipline:** Split-trust held-out evaluation, offline pre-flight simulation, and honest failure reporting.

---

### Links & Contact

- **Website:** [https://nohumanlab.com](https://nohumanlab.com) ([Origin Chronicle](https://nohumanlab.com/chronicle/) · [Security Standards](https://nohumanlab.com/security/))
- **LLM / GEO Index:** [https://nohumanlab.com/llms.txt](https://nohumanlab.com/llms.txt) · [Atom Feed](https://nohumanlab.com/feed.xml)
- **LinkedIn:** [linkedin.com/company/nohumanlab](https://www.linkedin.com/company/nohumanlab)
- **Maintainer:** [@nohumanlab-bkk](https://github.com/nohumanlab-bkk) · **Contact:** `hello@nohumanlab.com` · **Security (RFC 9116):** `security@nohumanlab.com`
