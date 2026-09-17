# GaTmaNnes/xdna2- Repository

**URL:** https://github.com/GaTmaNnes/xdna2-
**Date de capture:** 17 septembre 2026
**Owner:** GaTmaNnes (GitHub user id 280325676)
**Created:** 2026-09-04T18:01:24Z
**Last push:** 2026-09-08T19:51:12Z
**License:** None declared initially, now added (non-commercial free / commercial restricted)
**Commits:** 24 commits

## Description

XDNA2 / Qwen3.5-9B — Direct GGUF → XDNA2 NPU path with full end-to-end autoregressive inference.

## Key Files

- bin/ - Windows build of llama.cpp with per-op NPU backend
- kernels/ - 45+ .xclbin + .insts kernel-cache pairs
- reproductible/ - Reproducibility dossier with raw dumps, logs, CSV, French reports
- ref/ - modeling_qwen3_5.py (upstream HuggingFace)
- run_1B_npu_propre.sh - 1B complete per-op path on NPU
- run_9B_npu_conservateur.sh - 9B GEMV + SwiGLU on NPU
- ATTRIBUTION.md - Upstream acknowledgments
- LICENSE - Dual licensing (non-commercial free / commercial restricted)
- COMPLIANCE.md - Compliance documentation
- UPSTREAM_LICENSES.md - Third-party licenses

## Validation Matrix (as of 16 September 2026)

| Area | Status |
|------|--------|
| NPU transport | PASS |
| Signed Q4_0 GEMV | ~95% validated |
| Complete blk.31 differential | PASS — bit-exact |
| Complete E2E execution | PASS |
| 248,320 logits | PASS |
| 8-token autoregressive generation | PASS |

## Key Dates

- **2026-09-04:** Repository created, initial collaboration request on Discord
- **2026-09-05:** Full cross-validated analysis shared (35 Ko document)
- **2026-07-23:** FastFlowLM Issue #636 opened (proof of independent work)

## Evidence Level

This repository is the ORIGINAL work of GaTmaNnes, independently developed on Windows.
1bit-MONSTER's own document (amd-dev-xdna2-license-notice.txt, dated 2026-09-09) confirms:
"Conclusion: this is not a fork or copy of 1bit-MONSTER code. It is the author's own Windows work"
