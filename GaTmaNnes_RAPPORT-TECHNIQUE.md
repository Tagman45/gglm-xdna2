# GaTmaNnes/RAPPORT-TECHNIQUE Repository

**URL:** https://github.com/GaTmaNnes/RAPPORT-TECHNIQUE-Optimisation-de-l-inf-rence-LLM-sur-NPU-XDNA2
**Date de capture:** 17 septembre 2026
**Author:** GaTmaNnes
**Commits:** 16 commits
**Stars:** 0 | **Forks:** 0

## Title

RAPPORT TECHNIQUE : Optimisation de l'inférence LLM sur NPU XDNA2

## Executive Summary

"Standard quantization (INT4) is often theorized as a compute accelerator. Our empirical measurements on XDNA2 reveal that throughput is governed by geometric constraints, not precision. We report a 35-70% gain using 'Hardware Fitness' optimization."

## Key Technical Content

### 1. Empirical Performance Analysis
- INT4 vs INT8 shows no significant TPS gain (Compute Starvation)
- 99% correlation between (hidden_size % 512 == 0) and NPU efficiency
- Bottleneck: Underutilization of NPU tiles on non-aligned models

### 2. D2-Production Methodology
- ILP (Integer Linear Programming) for dtype allocation
- Objective: Maximize service value per layer
- Hardware Fitness optimization

### 3. Three Hypotheses (Original Research)

**H1 — TILING is the real bottleneck, not bandwidth**
- tile_util(h) = floor(h/8 / 256) × 256 / (h/8)
- Models with hidden_size multiple of 2048 perform best

**H2 — INT4 does NOT improve TPS on current XDNA2**
- INT4 is dequantized before NPU kernel execution
- AIE2 kernels operate in INT8 or BF16
- INT4 only provides storage benefit (G_storage=1.34)

**H3 — Dual Score: ILP storage + Roofline compute**
- Separates G_tps (speed) from G_storage (compression)
- λ thresholds for INT4/INT8/BF16 selection

### 4. Performance Results

| Model | hidden_size | tile_util | TPS |
|-------|-------------|-----------|-----|
| deepseek-r1:8b | 4096 | 1.000 | 10.75 |
| qwen3.5:2b | 2048 | 1.000 | 24.29 |
| lfm2:1.2b | 1536 | 1.000 | 50.99 |
| qwen3.5:9b | 3584 | ~0.50 | 7.68 |

### 5. Recommendations
1. Activate --pmode performance → +44% TPS
2. Choose hidden_size multiple of 2048
3. Prefer INT8 to INT4 for TPS
4. Use INT4 only if RAM is constraint

## Scripts in Repository

- d2_npu_xdna2.py — D2 optimization for XDNA2
- d2_xdna2_poc.py — PoC v1.0
- d2_xdna2_pocv2.py — PoC v2
- debug_fusion.py — Fusion debugging
- profile_flm.py — FLM profiling
- roofline_diagnose.py — Roofline analysis
- run_full_analysis.py — Full analysis pipeline
- test_*.py — Various tests

## Why This Matters

This repository proves:
1. **Original Research:** Custom methodology (D2-Production, Hardware Fitness)
2. **Deep Technical Understanding:** Tile utilization, INT4 execution path, roofline analysis
3. **Empirical Measurements:** Real benchmarks on XDNA2 hardware
4. **16 commits:** Substantial work over time
5. **French documentation:** Personal technical reports

## Key Dates

- **Juillet 2026:** FastFlowLM Issue #636 opened
- **Avril 2026:** Npu-amd repository created (13 avril 2026)
- **Septembre 2026:** xdna2- repository created (4 septembre 2026)

## Relationship to Dispute

This is a comprehensive technical report with original methodology, empirical measurements, and detailed analysis. It demonstrates deep expertise in XDNA2 NPU optimization that predates any collaboration with 1bit-MONSTER.

The work includes:
- Custom optimization framework (D2-Production)
- Original hypotheses about tile utilization
- Empirical performance measurements
- Detailed hardware analysis

This is not "stolen knowledge" — this is original research.
