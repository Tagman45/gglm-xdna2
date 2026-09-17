# Code 1bit — build_npu.sh

**Source:** https://github.com/1bit-MONSTER/1bit-MONSTER/blob/main/engine/npu/build_npu.sh
**Date:** Septembre 2026

---

## LIGNES CLÉS

```bash
#!/bin/bash
# build_npu.sh — Build all model variants of the universal NPU engine
set -euo pipefail

SRCDIR="$(cd "$(dirname "$0")" && pwd)"
BUILDDIR="$SRCDIR/build"
SRC="$SRCDIR/src/npu_engine_universal.cpp"
DEQUANT="$SRCDIR/src/dequant_q4nx.cpp"
DEQUANT_O="$BUILDDIR/dequant_q4nx.o"
INSTR_GEN="$SRCDIR/src/gemm_npu_instructions.cpp"
INSTR_GEN_O="$BUILDDIR/gemm_npu_instructions.o"

# Zaya decode path (zaya_decode_main — CCA attention on CPU, MoE FFN on NPU,
# NPU_FUSED=1 fused GU->SiLU->D mode). npu_engine_universal dispatches to it
# when the model header contains "zaya", so it must be linked into every
# variant. Requires the generators/ include dir (silu_quant.h) + -mavx2
# (zaya_moe_cpu.h uses AVX2 for the host amax pass).
ZAYA_DECODE="$SRCDIR/src/zaya_decode.cpp"
ZAYA_DECODE_O="$BUILDDIR/zaya_decode.o"

# XRT headers at /usr/include, libs at system default path
XRT_INC="/usr/include"
REPO_ROOT="$(cd "$SRCDIR/../.." && pwd)"

mkdir -p "$BUILDDIR"

# One-time: compile dequantizer
if [ ! -f "$DEQUANT_O" ] || [ "$DEQUANT" -nt "$DEQUANT_O" ]; then
    echo "gcc -c -O3 -o $DEQUANT_O $DEQUANT"
    gcc -c -O3 -o "$DEQUANT_O" "$DEQUANT"
fi

# One-time: compile NPU instruction generator
if [ ! -f "$INSTR_GEN_O" ] || [ "$INSTR_GEN" -nt "$INSTR_GEN_O" ]; then
    echo "g++ -c -std=c++26 -O3 -o $INSTR_GEN_O $INSTR_GEN"
    g++ -c -std=c++26 -O3 -fopenmp -I"$SRCDIR"/src -I"$SRCDIR"/include -I$XRT_INC \
        -o "$INSTR_GEN_O" "$INSTR_GEN"
fi

# One-time: compile the Zaya decode path
if [ ! -f "$ZAYA_DECODE_O" ] || [ "$ZAYA_DECODE" -nt "$ZAYA_DECODE_O" ]; then
    echo "g++ -c -std=c++26 -O3 -mavx2 -o $ZAYA_DECODE_O $ZAYA_DECODE"
    g++ -c -std=c++26 -O3 -mavx2 -fopenmp -DONEBP_SUPPORT \
        -I"$SRCDIR"/src -I"$SRCDIR"/include -I"$SRCDIR"/generators \
        -I"$REPO_ROOT"/include -I$XRT_INC \
        -o "$ZAYA_DECODE_O" "$ZAYA_DECODE"
fi

# Models to build
MODELS=(
    "qwen3_0_6b"
    "qwen3_8b"
    "qwen3_vl_4b"
    "llama"
    "gemma4_e2b"
    "qwen3_6_moe_35b"
    "qwen3_5_4b"
    "gemma4_e4b"
    "phi4_mini_4b"
    "nanbeige4_1_3b"
    "zr1"
    "deepseek_v4_flash"
    "qwen3_1_7b"
    "qwen3_4b"
    "qwen3_14b"
    "gemma3_1b"
    "gemma3_4b"
    "smollm2_135m"
)

CXX="${CXX:-g++}"

# XRT uses shared libs (must come AFTER source on command line)
LIBS=(-lxrt_coreutil -lxrt_core -laiebu -luuid -lm -ldl)
CXXFLAGS=(-std=c++26 -O3 -mavx2 -fopenmp -DONEBP_SUPPORT -I"$SRCDIR/src" -I"$SRCDIR/include" -I"$SRCDIR/generators" -I"$REPO_ROOT/include" -I"$XRT_INC")
ENGINE_OBJS=("$DEQUANT_O" "$INSTR_GEN_O" "$ZAYA_DECODE_O")

echo "=== Building NPU engine variants ==="

for model in "${MODELS[@]}"; do
    binary="$BUILDDIR/npu_engine_$model"
    echo ""
    echo "--- $model -> $binary ---"
    $CXX "-DMODEL_$model" "${CXXFLAGS[@]}" -o "$binary" "$SRC" "${ENGINE_OBJS[@]}" "${LIBS[@]}"
    ls -lh "$binary"
done

# Also build a default (qwen3_0_6b) as npu_engine for backward compats
echo ""
echo "--- default (qwen3_0_6b) -> $BUILDDIR/npu_engine ---"
$CXX -DMODEL_qwen3_0_6b "${CXXFLAGS[@]}" -o "$BUILDDIR/npu_engine" "$SRC" "${ENGINE_OBJS[@]}" "${LIBS[@]}"
ls -lh "$BUILDDIR/npu_engine"

echo ""
echo "=== All builds complete ==="
ls -lh "$BUILDDIR"/npu_engine*
```

---

## ANALYSE

### Ligne clé:

```bash
# XRT uses shared libs (must come AFTER source on command line)
LIBS=(-lxrt_coreutil -lxrt_core -laiebu -luuid -lm -ldl)
```

### Ce que cela prouve:

1. **1bit utilise `xrt_coreutil`** — la même librairie que GaTmaNnes a documentée en avril 2026
2. **1bit utilise `xrt_core`** — la librairie principale XRT
3. **1bit utilise `aiebu`** — la librairie AIE (AI Engine)

### Correspondance avec GaTmaNnes:

| Document GaTmaNnes (avril 2026) | Code 1bit (septembre 2026) |
|----------------------------------|----------------------------|
| "xrt_coreutil.dll" | `-lxrt_coreutil` |
| "Buffer Object (BO) allocation" | `xrt::bo` |
| "Descriptor submission structures" | Utilisé dans le code |

---

**Preuve sauvegardée le 17 septembre 2026**
