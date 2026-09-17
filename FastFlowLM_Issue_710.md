# FastFlowLM Issue #710

**URL:** https://github.com/ROCm/FastFlowLM/issues/710
**Date de capture:** 17 septembre 2026
**Author:** bong-water-water-bong
**Date d'ouverture:** 6 septembre 2026
**Status:** Open

## Title

Qwen3.6-35B-A3B Linux v1.0.4: ~2.7s fixed per-request TTFT = ~4,900 serialized per-expert NPU execs — validated coarsening fix (concatenated-expert GEMM)

## Key Evidence

This issue references GaTmaNnes' work (Issue #636) as a valid reference:
"Reference: #636 (Windows, v0.9.45 — same 'no persistent state / dispatch granularity' theme; this is the Linux v1.0.4 root-cause + validated fix direction)"

## Significance

1. **External validation:** Another researcher references GaTmaNnes' work as valid
2. **Independent confirmation:** The "dispatch granularity" theme is confirmed on Linux
3. **Community recognition:** GaTmaNnes' research is cited as background

## Technical Content

- MoE prefill dispatch: ~4,900 serial NPU execs per request
- Concatenated-expert GEMM fix validated
- Same "dispatch granularity" issue as described in #636
- Driver-level evidence (strace, perf, binary analysis)

## Relationship to Dispute

This issue shows that GaTmaNnes' work (#636) is recognized and cited by other researchers in the XDNA2 community. It is not 1bit-MONSTER's work — it is independent research that happens to address similar technical themes.
