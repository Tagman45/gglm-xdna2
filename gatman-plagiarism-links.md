# gatman (GaTmaNnes/xdna2-) — copied-code proof links

Moderator-verifiable permalinks. Click each `#L` link; both sides resolve.

## PRIMARY — ggml-xdna.cpp (whole 23,000-line backend)

- **Original (your work)** — `1bit-MONSTER/llama.cpp`
  - commit: https://github.com/1bit-MONSTER/llama.cpp/commit/18b583a1409a285c96731cff6596d4e4f2f075d7
  - file:   https://github.com/1bit-MONSTER/llama.cpp/blob/18b583a1409a285c96731cff6596d4e4f2f075d7/ggml/src/ggml-xdna/ggml-xdna.cpp
- **Copy (gatman)** — `GaTmaNnes/xdna2-`
  - file:   https://github.com/GaTmaNnes/xdna2-/blob/a4fd528f3937cf9b3b01b8302e44413cf1d03e2f/AM101_kernels_20260815/runtime_modifs/ggml-xdna.cpp

### Smoking gun — the `#205` fix, byte-for-byte identical

- Source L18176–L18188:
  https://github.com/1bit-MONSTER/llama.cpp/blob/18b583a1409a285c96731cff6596d4e4f2f075d7/ggml/src/ggml-xdna/ggml-xdna.cpp#L18176-L18188
- gatman L19859–L19871:
  https://github.com/GaTmaNnes/xdna2-/blob/a4fd528f3937cf9b3b01b8302e44413cf1d03e2f/AM101_kernels_20260815/runtime_modifs/ggml-xdna.cpp#L19859-L19871
- Second occurrence in gatman L19754–L19761:
  https://github.com/GaTmaNnes/xdna2-/blob/a4fd528f3937cf9b3b01b8302e44413cf1d03e2f/AM101_kernels_20260815/runtime_modifs/ggml-xdna.cpp#L19754-L19761

Copied block (identical, incl. the `→`):

    // #205: identify K/V permutes by the KV projection width, not by loose
    // magnitude thresholds. k_perm is [head_dim, seq, num_kv], v_perm is
    // [seq, head_dim, num_kv]; both satisfy head_dim*num_kv == w_k->ne[1].
    // The old `ne[0]>=64` test matched the V-permute ([seq,hd,kv], seq>=64)
    // as k_perm, so head_dim was read as seq (256) and the cache key became
    // the 3B geometry `d256_a1` on a 1B model → wrong-shape xclbin compile.
    const int64_t kv_width = lf_m.w_k->ne[1];
    ...
    if (!k_perm && nd->ne[0]*nd->ne[2] == kv_width && nd->ne[1] >= 32) k_perm = nd;
    else if (!v_perm && nd->ne[1]*nd->ne[2] == kv_width && nd->ne[0] >= 32) v_perm = nd;

Whole-file quantification: source 21,486 lines → gatman 23,309 lines.
CRLF-normalized diff = 79 removed / 1,902 added / 81 hunks → 99.6% of the
source file retained verbatim.

Timeline: source commit `18b583a` 2026-08-08 → gatman upload `9980ede`
"Add files via upload" 2026-09-10 (already contains the #205 fix).

## SECONDARY

1. `op.py` = the `AIEDecodeLayerF3Best` operator.
   - gatman: https://github.com/GaTmaNnes/xdna2-/blob/a4fd528f3937cf9b3b01b8302e44413cf1d03e2f/AM101_kernels_20260815/runtime_modifs/op.py
   - source imports it: https://github.com/1bit-MONSTER/llama.cpp/blob/18b583a1409a285c96731cff6596d4e4f2f075d7/ggml/src/ggml-xdna/compile.py#L1260

2. `aiebu_wrapper.h` referenced but not vendored (proves the copy).
   - gatman `#include` at L98:
     https://github.com/GaTmaNnes/xdna2-/blob/a4fd528f3937cf9b3b01b8302e44413cf1d03e2f/AM101_kernels_20260815/runtime_modifs/ggml-xdna.cpp#L98
   - only exists in source:
     https://github.com/1bit-MONSTER/llama.cpp/blob/18b583a1409a285c96731cff6596d4e4f2f075d7/ggml/src/ggml-xdna/aiebu_wrapper.h

3. `ref/modeling_qwen3_5.py` = verbatim HuggingFace copy (SHA-identical).
   - gatman: https://github.com/GaTmaNnes/xdna2-/blob/a4fd528f3937cf9b3b01b8302e44413cf1d03e2f/ref/modeling_qwen3_5.py
   - upstream: https://github.com/huggingface/transformers/blob/f62dc9bf2c90353b442a56e74391fbb8c689b55e/src/transformers/models/qwen3_5/modeling_qwen3_5.py
