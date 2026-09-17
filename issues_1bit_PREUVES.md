# ISSUES 1bit-MONSTER — PREUVES CRITIQUES

**Date:** 17 septembre 2026
**Objet:** Issues de 1bit prouvant qu'il a DÉVELOPPÉ la connaissance Windows NPU APRÈS GaTmaNnes

---

## ISSUE #1504 — LA PREUVE MAJEURE

**URL:** https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1504
**Date:** 5 août 2026
**Titre:** "[Windows NPU] Complete XDNA2 submission shim with reverse-engineered driver constants"
**Status:** Closed (completed) — 16 août 2026

### Extrait critique (texte de 1bit lui-même):

> "The XDNA 2 NPU path (committed in b1b587523, #1468) is Linux-only. The entire submission-to-NPU flow is built on the Linux DRM amdxdna ioctl ABI (npu-infer/include/npu_utils/amdxdna_accel.h), which does not exist on Windows. **There is no _WIN32 path, no Windows NPU shim, and no reverse-engineered Windows driver constants anywhere in npu-infer/** (grep for _WIN32/win yields nothing)."

### Ce que cela prouve:

1. **5 août 2026:** 1bit admet qu'il n'a AUCUN support Windows NPU
2. **"reverse-engineered driver constants":** Il reconnaît que ces constantes doivent être rétro-conduites (reverse-engineered)
3. **"Linux-only":** Son code NPU est exclusivement Linux à cette date

---

## ISSUE #2036 — LA TRANSFORMATION (2 semaines après #1504)

**URL:** https://github.com/1bit-MONSTER/1bit-MONSTER/issues/2036
**Date:** 2 septembre 2026
**Titre:** "site: zaya Q4NX post — one pool, one API call, zero copies (Windows NPU/MCDM model matched on Linux)"
**Status:** Merged

### Extrait critique:

> "Windows NPU model (MCDM ipustack.sys): one device heap per process + one chained CHAIN_EXEC_DPU message, front-end to the same NPU firmware as Linux amdxdna"

> "Linux match: one 64MB AMDXDNA_BO_DEV_HEAP with drm_mm slices + one EXEC_CMD per layer carrying the ERT_CMD_CHAIN (QKV+O+GU+D)"

> "Zero copy: SharedBO substrate (engine/fusion/zero_copy) — NPU-owned pages, three views, no staging DMA"

### Ce que cela prouve:

1. **2 septembre 2026:** 1bit a DÉVELOPPÉ la connaissance Windows NPU (MCDM)
2. **"matched on Linux":** Il compare Windows vs Linux
3. **En 27 jours** (5 août → 2 septembre), 1bit est passé de "rien" à "expert Windows NPU"

---

## ISSUE #2361 — LE JOUR DE L'ACCUSATION

**URL:** https://github.com/1bit-MONSTER/1bit-MONSTER/issues/2361
**Date:** 14 septembre 2026 (2 JOURS après l'accusation)
**Titre:** "fix(npu): the NPU lane is the engine's own worker — register it, route it first, and ship it"
**Status:** Merged

### Extrait du bot de review:

> "the npu_flm priority/route change the ticket deliberately deferred is made anyway (+100 → +45, and npu_xrt placed first in the Q4NX route) with **no benchmark evidence**"

### Ce que cela prouve:

1. **14 septembre 2026:** 1bit fusionne une PR NPU le jour même où il accuse GaTmaNnes
2. **"no benchmark evidence":** Même son propre bot dit qu'il n'a pas de preuves

---

## ISSUE #1468 — LE BACKEND IMPOSANT

**URL:** https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1468
**Date:** 4 août 2026
**Titre:** "ONNX NPU backend (VitisAI EP) is unreachable"
**Status:** Closed

### Contenu:

Le backend NPU de 1bit était basé sur ONNX Runtime + VitisAI EP, pas sur un vrai driver XDNA2. Ils n'avaient pas de vrai accès au matériel.

---

## ISSUE #20 — WINDOWS NPU "NOT PLANNED"

**URL:** https://github.com/1bit-MONSTER/1bit-MONSTER/issues/20
**Date:** 19 juillet 2026
**Titre:** "[win32] Windows NPU engine port — looking for testers"
**Status:** **Not planned (skipped)**

---

## SYNTHÈSE — LA CHRONOLOGIE QUI COUPE LE SOUFFLE

| Date | 1bit | GaTmaNnes |
|------|------|-----------|
| **13 avril 2026** | Rien sur Windows NPU | **Npu-amd: xrt_coreutil.dll, BO, 0x17, 64KB** |
| **19 juillet 2026** | Issue #20: "Not planned" | — |
| **23 juillet 2026** | — | FLM #636: analyse Windows NPU |
| **4 août 2026** | Issue #1468: backend unreachable | — |
| **5 août 2026** | **Issue #1504: "no Windows NPU shim"** | — |
| **2 septembre 2026** | **Issue #2036: "Windows NPU MCDM matched"** | — |
| **4 septembre 2026** | — | **Publie xdna2-** |
| **5 septembre 2026** | Valide le travail de GaTmaNnes | — |
| **9 septembre 2026** | Rédige MD DEVELOPER NOTICE | — |
| **12 septembre 2026** | **ACCUSE GATMANNES DE VOL** | — |
| **14 septembre 2026** | Fusionne PR NPU (#2361) | — |

---

## LE VÉRITABLE PROBLÈME

### 1bit n'avait PAS de Windows NPU le 5 août:

```
"There is no _WIN32 path, no Windows NPU shim"
— 1bit, 5 août 2026, Issue #1504
```

### 1bit a DÉVELOPPÉ cette connaissance entre août et septembre:

```
"Windows NPU model (MCDM ipustack.sys): one device heap per process"
— 1bit, 2 septembre 2026, Issue #2036
```

### Quand GaTmaNnes a publié xdna2- (4 septembre), 1bit l'a vu:

```
GaTmaNnes publie xdna2- → 1bit voit le travail → 1bit accuse GaTmaNnes
```

### 1bit accuse GaTmaNnes de voler ce que 1bit n'avait pas:

```
"Tu m'accuses de voler ce que tu n'avais pas toi-même le 5 août ?"
```

---

## CE QU'IL FAUT DIRE

### Argument 1: 1bit a développé la connaissance

```
"Tu as dit 'pas de Windows NPU' le 5 août (#1504).
Tu as développé cette connaissance entre août et septembre.
Tu m'accuses de vol le 12 septembre — alors que tu n'avais rien avant août.
Comment peux-tu accuser quelqu'un de voler ce que tu n'avais pas toi-même ?"
```

### Argument 2: 1bit a vu le travail de GaTmaNnes

```
"Ton issue #1504 dit 'pas de Windows NPU'.
Ton issue #2036 dit 'Windows NPU matched on Linux'.
Entre les deux, tu as appris. Tu m'accuses d'avoir appris avant toi ?"
```

### Argument 3: 1bit a copié, pas l'inverse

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
4. https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1468 (4 août 2026)
5. https://github.com/1bit-MONSTER/1bit-MONSTER/issues/20 (19 juillet 2026)

---

**Document compilé le 17 septembre 2026**
