# FastFlowLM Issue #636

**URL:** https://github.com/ROCm/FastFlowLM/issues/636
**Date de capture:** 17 septembre 2026
**Author:** gatman45
**Date d'ouverture:** 23 juillet 2026
**Status:** Open

## Title

FastFlowLM / XDNA2 — Performance Observations & Validation Roadmap

## Summary

This issue is a comprehensive, independently authored performance analysis of XDNA2 NPU inference on Windows. It was opened by gatman45 on July 23, 2026, predating the collaboration with 1bit-MONSTER.

## Key Evidence of Independent Work

1. **Author:** gatman45 (GaTmaNnes)
2. **Date:** July 23, 2026 (over 6 weeks before the Discord dispute)
3. **Methodology:** Custom instrumentation on Windows 11, AMD Ryzen AI 9 365
4. **Content:** Original measurements, not derived from 1bit-MONSTER

## Methodology Section

All measurements obtained on:
- Hardware: AMD Ryzen AI 9 365 (Strix Point), 32 GB DDR5
- Software: Windows 11 Pro, FLM v0.9.45
- Instrumentation: Custom wrapper DLL, ETW tracing, hwmonitor polling

## Key Findings

- XDNA2 provides ~50 TOPS INT8 theoretical peak
- CPU-side dispatch: ~60 ms/token (~54% of execution)
- Effective NPU compute: ~5 ms/token
- ~3064 XRT calls, ~50 IOCTLs per token
- ~2362 ms per-request overhead

## Why This Matters

This issue proves GaTmaNnes was doing ORIGINAL research on XDNA2 NPU performance on Windows BEFORE collaborating with 1bit-MONSTER. The work is independently documented with custom instrumentation, methodology, and findings.

## Relationship to Issue #710

Issue #710 (bong-water-water-bong) references #636 as:
"Reference: #636 (Windows, v0.9.45 — same 'no persistent state / dispatch granularity' theme)"

This shows the XDNA2 research community recognizes #636 as independent work.
