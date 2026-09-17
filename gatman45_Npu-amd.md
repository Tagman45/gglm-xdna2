# gatman45/Npu-amd Repository

**URL:** https://github.com/gatman45/Npu-amd
**Date de capture:** 17 septembre 2026
**Author:** gatman45
**Date de création:** 13 avril 2026
**Commits:** 2 commits
**Stars:** 0 | **Forks:** 0

## Title

XDNA2 NPU Runtime — Empirical Stability Findings on Strix Point (HX 370)

## Date Critique

**13 avril 2026** — Plus de 4 MOIS AVANT le conflit Discord (septembre 2026)

## Hardware

- Acer Nitro 16S IA
- AMD Ryzen AI 9 HX 370 (Strix Point)
- DDR5 5600 MT/s
- Driver: xdna-driver 7.0.3.57
- Runtime: XRT (xrt_coreutil.dll)

## Key Findings (Original Research)

### 1. Descriptor Padding Threshold
- **~152 bytes** required for stable execution of larger models (4B–9B)
- Stable region within ~48–192B range

### 2. Memory Configuration
- Memory flag **0x17** for large buffer allocations
- **64KB alignment** for buffers above threshold size

### 3. Stability Results
- No instability observed across **50+ inference runs**
- Previously observed WinError 10054 / WinError 10061 fully resolved

### 4. Performance Gains
- **+70% decode throughput** with --pmode performance (lfm2:1.2b)
- **-39% total inference time**
- Pattern suggests INT4 weights undergo intermediate conversion

### 5. INT4 Execution Path
- INT4 weights NOT executed natively end-to-end
- Intermediate conversion step (INT4 → INT8 or FP16)
- Converted tensors transit through system RAM

## Methodology

- Read-only proxy layer over xrt_coreutil.dll
- Black-box profiling of XRT runtime
- Cross-referenced with open source:
  - xdna-driver
  - XRT (Xilinx/XRT)
  - llvm-project (amd fork)
  - mlir-aie
  - Triton-XDNA
  - IRON architecture docs

## Why This Matters

This repository proves:
1. **Antériorité:** Travail daté du 13 avril 2026
2. **Indépendance:** Recherche originale avec méthodologie propre
3. **Expertise:** Découvertes techniques profondes (descriptor padding, memory flags)
4. **Matériel identique:** Même hardware que utilisé ensuite (Acer Nitro, HX 370)

## Relationship to Dispute

1bit claimed "reverse-engineered in 4 days" in September 2026.
GaTmaNnes had already published detailed empirical findings in APRIL 2026.

This is irrefutable proof of independent work predating any collaboration.
