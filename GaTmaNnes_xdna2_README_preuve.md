# README GaTmaNnes/xdna2- — Preuve de travail original

**Source:** https://github.com/GaTmaNnes/xdna2-
**Date du commit:** 16 septembre 2026

---

## CONCEPTS AVANCÉS DANS LE TRAVAIL DE GA TMANNES

### 1. Model-Driven Compiler — Long-Term Architecture

```
MODEL → Analysis → IR → XDNA2 Codegen → XCLBIN/PDI → Validation → Executable Cache → Runtime
```

**Spécialisation pilotée par:**
- Model architecture
- Tensor shapes
- Quantization
- Memory layout
- NPU topology
- Tile allocation
- DMA traffic

**1bit n'a PAS cette vision architecture.**

---

### 2. RPC Architecture — Race Closed

**Système RPC complet avec:**
- Per-request state
- Unique request sequencing
- Anti-replay handling
- Worker heartbeat validation

**7 workers persistants:** q, k, v, o, gate, up, down

**Condition de prêt:** `7 / 7 fresh heartbeats`

**1bit n'a PAS ce système RPC.**

---

### 3. Host Storage Bottleneck — RESOLVED

**Problème précédent:**
- Disk utilization ≈ 98%
- Pack preparation: up to ~30 minutes

**Résolution:**
- Migration vers C::
- RPC working data
- XCLBIN artifacts
- GGUF model (~5.3 GB)

**Résultat:** Pack preparation ≈ 13 seconds

**1bit n'a PAS documenté cette optimisation.**

---

### 4. Resident Launcher

**Mesuré:** 10.23 ms

**Métriques séparées requises:**
- request submission latency
- host/RPC latency
- launcher latency
- NPU execution latency
- synchronization latency
- result readback latency
- complete operation wall time

**1bit n'a PAS cette métrique de latence.**

---

### 5. Evidence Levels (Système de classification)

**GaTmaNnes utilise un système rigoureux:**
- PROVEN
- MEASURED
- SUPPORTED HYPOTHESIS
- TARGET
- OPEN

**1bit n'a PAS ce système de classification.**

---

### 6. Validation Matrix

| Validation area | Status |
|-----------------|--------|
| NPU transport | **PASS** |
| Transport integrity checks | **PASS — 6/6 SHA** |
| Signed Q4_0 GEMV | **~95% validated** |
| Complete blk.31 differential validation | **PASS — bit-exact** |
| Cross-layer validation blk.7 | **PASS** |
| Real model-state NPU execution | **PASS — tested across 8 layers** |
| Complete 32-layer CPU chain | **PASS** |
| Real tokenizer | **PASS** |
| Full vocabulary output | **PASS — 248,320 logits** |
| Resident RPC workers | **PASS — 7/7** |
| Per-request RPC protocol | **PASS** |
| RPC anti-replay protection | **PASS** |
| 8-position prefill | **PASS** |
| 8-token autoregressive generation | **PASS** |
| Complete E2E execution | **PASS** |

---

### 7. Quick Start Scripts

```bash
# 1B — complete per-op path on NPU (attention included)
bash run_1B_npu_propre.sh
# Expected: "The capital of France is Paris." ~5.2 t/s

# 9B — GEMV + SwiGLU on NPU, CPU attention (only clean 9B path)
bash run_9B_npu_conservateur.sh
# Expected: ~1.8 t/s, clean text output
```

**Environment:** AMD Ryzen AI 9 365 (Strix Point), Windows 11, GGML backend, XRT driver, XDNA2 NPU

---

## CONCLUSION

Ce README montre un travail **ORIGINAL et AVANCÉ** avec:

1. **Architecture unique** — Model-Driven Compiler
2. **Système RPC complet** — 7 workers, anti-replay, heartbeat
3. **Optimisation storage** — 30 min → 13 sec
4. **Métriques précises** — 10.23 ms launcher
5. **Système de validation** — PROVEN/MEASURED/SUPPORTED
6. **Scripts reproductibles** — 1B et 9B

**Ce travail EST original et antérieur à 1bit.**

---

**Preuve sauvegardée le 17 septembre 2026**
