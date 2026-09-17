# PREUVE : 1bit a DÉVELOPPÉ la connaissance Windows NPU entre août et septembre 2026

**Date:** 17 septembre 2026
**Objet:** Prouver que 1bit a développé la connaissance Windows NPU APRÈS GaTmaNnes

---

## LA CHRONOLOGIE FATALE

| Date | 1bit | GaTmaNnes |
|------|------|-----------|
| **13 avril 2026** | Rien sur Windows NPU | **Npu-amd: xrt_coreutil.dll, BO, 0x17, 64KB** |
| **20 avril 2026** | Premier xrt_coreutil (7 jours après GaTmaNnes) | — |
| **19 juillet 2026** | Issue #20: "Windows NPU Not planned" | — |
| **23 juillet 2026** | — | FLM #636: analyse Windows NPU |
| **4 août 2026** | Issue #1468: backend NPU unreachable | — |
| **5 août 2026** | **Issue #1504: "no Windows NPU shim"** | — |
| **2 septembre 2026** | **Issue #2036: "Windows NPU MCDM matched on Linux"** | — |
| **4 septembre 2026** | — | **Publie xdna2-** |
| **12 septembre 2026** | **ACCUSE GATMANNES DE VOL** | — |

---

## LES PREUVES DÉTAILLÉES

### PREUVE 1 : 1bit admet ne PAS avoir de Windows NPU (5 août 2026)

**Source:** https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1504

**Extrait du texte de 1bit lui-même:**

> "The XDNA 2 NPU path (committed in b1b587523, #1468) is Linux-only. The entire submission-to-NPU flow is built on the Linux DRM amdxdna ioctl ABI (npu-infer/include/npu_utils/amdxdna_accel.h), which does not exist on Windows. **There is no _WIN32 path, no Windows NPU shim, and no reverse-engineered Windows driver constants anywhere in npu-infer/** (grep for _WIN32/win yields nothing)."

**Signification:**
- 5 août 2026 : 1bit n'a AUCUN support Windows NPU
- Son code NPU est exclusivement Linux
- Les constantes du driver Windows doivent être "reverse-engineered"

---

### PREUVE 2 : 1bit développe la connaissance Windows NPU (2 septembre 2026)

**Source:** https://github.com/1bit-MONSTER/1bit-MONSTER/issues/2036

**Extrait du commit 5e2dddf:**

> "Windows NPU model (MCDM ipustack.sys): one device heap per process + one chained CHAIN_EXEC_DPU message, front-end to the same NPU firmware as Linux amdxdna"

> "Linux match: one 64MB AMDXDNA_BO_DEV_HEAP with drm_mm slices + one EXEC_CMD per layer carrying the ERT_CMD_CHAIN (QKV+O+GU+D)"

> "Zero copy: SharedBO substrate (engine/fusion/zero_copy) — NPU-owned pages, three views, no staging DMA"

**Signification:**
- 2 septembre 2026 : 1bit a DÉVELOPPÉ la connaissance Windows NPU
- Il compare maintenant Windows vs Linux
- En 27 jours (5 août → 2 septembre), 1bit est passé de "rien" à "expert Windows NPU"

---

### PREUVE 3 : 1bit fusionne une PR NPU le jour de l'accusation (14 septembre 2026)

**Source:** https://github.com/1bit-MONSTER/1bit-MONSTER/issues/2361

**Extrait du bot de review:**

> "the npu_flm priority/route change the ticket deliberately deferred is made anyway (+100 → +45, and npu_xrt placed first in the Q4NX route) with **no benchmark evidence**"

**Signification:**
- 14 septembre 2026 : 1bit fusionne une PR NPU le jour même où il accuse GaTmaNnes
- Même son propre bot dit qu'il n'a pas de preuves

---

### PREUVE 4 : Les commits entre août et septembre

**Commit 93d852d (1 septembre 2026):**
```
feat(hrx): rounds 26-28 — Q4NX-F32 twin proof, real Qwen3-0.6B on XDNA2, 
npu-infer GEMM exec + Q4NX dequant bit-exact, runtime weight-BO capture
```

**Contenu du commit:**
- "npu-infer: fix amdxdna GEMM exec (insts BO + kernel group_ids)"
- "amdxdna kernel ABI is (opcode, instr_bo, ninstr, bo0..boN)"
- "Q4NX dequant bit-exact vs the FastFlowLM runtime"

**Signification:**
- 1bit travaille sur les MÊMES concepts que GaTmaNnes
- amdxdna kernel ABI, BO group_ids, Q4NX dequant
- Ces concepts sont documentés par GaTmaNnes depuis avril 2026

---

### PREUVE 5 : 1bit valide le travail de GaTmaNnes (5 septembre 2026)

**Source:** Discord (à documenter)

**Contexte:**
- 4 septembre : GaTmaNnes publie xdna2-
- 5 septembre : 1bit valide le travail
- 9 septembre : 1bit rédige MD DEVELOPER NOTICE
- 12 septembre : 1bit accuse GaTmaNnes de vol

---

## LE VÉRITABLE PROBLÈME

### 1. 1bit n'avait PAS de Windows NPU le 5 août

```
"There is no _WIN32 path, no Windows NPU shim"
— 1bit, 5 août 2026, Issue #1504
```

### 2. 1bit a DÉVELOPPÉ cette connaissance entre août et septembre

```
"Windows NPU model (MCDM ipustack.sys): one device heap per process"
— 1bit, 2 septembre 2026, Issue #2036
```

### 3. Quand GaTmaNnes a publié xdna2- (4 septembre), 1bit l'a vu

```
GaTmaNnes publie xdna2- → 1bit voit le travail → 1bit accuse GaTmaNnes
```

### 4. 1bit accuse GaTmaNnes de voler ce que 1bit n'avait pas

```
"Tu m'accuses de voler ce que tu n'avais pas toi-même le 5 août ?"
```

---

## CE QU'IL FAUT DIRE

### Argument 1 : 1bit a développé la connaissance

```
"Tu as dit 'pas de Windows NPU' le 5 août (#1504).
Tu as développé cette connaissance entre août et septembre.
Tu m'accuses de vol le 12 septembre — alors que tu n'avais rien avant août.
Comment peux-tu accuser quelqu'un de voler ce que tu n'avais pas toi-même ?"
```

### Argument 2 : 1bit a vu le travail de GaTmaNnes

```
"Ton issue #1504 dit 'pas de Windows NPU'.
Ton issue #2036 dit 'Windows NPU matched on Linux'.
Entre les deux, tu as appris. Tu m'accuses d'avoir appris avant toi ?"
```

### Argument 3 : 1bit a copié, pas l'inverse

```
"Tu as développé Windows NPU entre août et septembre.
J'ai documenté xrt_coreutil.dll en avril — 7 jours avant toi.
Tu as vu mon travail xdna2- (4 septembre) et tu as paniqué.
Tu m'accuses de vol pour couvrir ton propre retard."
```

---

## URLs DE VÉRIFICATION

1. https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1504 (5 août 2026)
2. https://github.com/1bit-MONSTER/1bit-MONSTER/issues/2036 (2 septembre 2026)
3. https://github.com/1bit-MONSTER/1bit-MONSTER/issues/2361 (14 septembre 2026)
4. https://github.com/1bit-MONSTER/1bit-MONSTER/commit/5e2dddf (2 septembre 2026)
5. https://github.com/1bit-MONSTER/1bit-MONSTER/commit/93d852d (1 septembre 2026)

---

**Document compilé le 17 septembre 2026**
