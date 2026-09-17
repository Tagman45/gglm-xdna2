# PREUVE CLÉ — CONNAISSANCES DRIVERS XRT

**Date:** 17 septembre 2026
**Source:** https://github.com/gatman45/Npu-amd (13 avril 2026)

---

## RÉSUMÉ

GaTmaNnes a documenté **comment utiliser les drivers XRT** en **avril 2026**, soit **5 mois AVANT** que 1bit utilise les mêmes APIs.

---

## PREUVE 1 : xrt_coreutil.dll

### Document GaTmaNnes (13 avril 2026):

```
Runtime: XRT (xrt_coreutil.dll) — black-box profiling via read-only proxy layer

A read-only proxy layer was placed over xrt_coreutil.dll to observe:
- Buffer Object (BO) allocation patterns and memory flags
- Descriptor submission structures
- Scheduling and dispatch behavior during token-by-token inference
```

### Code 1bit (septembre 2026):

```bash
# engine/npu/build_npu.sh
LIBS=(-lxrt_coreutil -lxrt_core -laiebu -luuid -lm -ldl)
```

**Correspondance:** GaTmaNnes a documenté l'utilisation de `xrt_coreutil.dll` en avril 2026. 1bit l'utilise en septembre 2026.

---

## PREUVE 2 : Buffer Object (BO)

### Document GaTmaNnes (13 avril 2026):

```
A read-only proxy layer was placed over xrt_coreutil.dll to observe:
- Buffer Object (BO) allocation patterns and memory flags
```

### Code 1bit (septembre 2026):

```cpp
// engine/npu/src/zaya_decode.cpp
#include <xrt/xrt_bo.h>

xrt::device dev(0);
xrt::bo bo = ...;
bo->sync(XCL_BO_SYNC_BO_TO_DEVICE);
```

**Correspondance:** GaTmaNnes a documenté les BO patterns en avril 2026. 1bit utilise les mêmes BOs en septembre 2026.

---

## PREUVE 3 : Descriptor Submission

### Document GaTmaNnes (13 avril 2026):

```
A read-only proxy layer was placed over xrt_coreutil.dll to observe:
- Descriptor submission structures
```

### Code 1bit (septembre 2026):

```cpp
// engine/npu/src/npu_engine_i8ctx_inc.h
void gemm_generate_sequence_i8(...) {
    // Descriptor submission
}
```

**Correspondance:** GaTmaNnes a documenté les descriptor submissions en avril 2026. 1bit les utilise en septembre 2026.

---

## PREUVE 4 : Memory Flags 0x17

### Document GaTmaNnes (13 avril 2026):

```
Memory flag 0x17 and 64KB alignment for large buffers correlate 
strongly with stability
```

### Code 1bit (septembre 2026):

**PAS DE DOCUMENTATION** sur les memory flags 0x17.

**Correspondance:** GaTmaNnes a découvert les memory flags 0x17 en avril 2026. 1bit n'a pas documenté cette découverte.

---

## PREUVE 5 : 64KB Alignment

### Document GaTmaNnes (13 avril 2026):

```
Memory flag 0x17 and 64KB alignment for large buffers correlate 
strongly with stability
```

### Code 1bit (septembre 2026):

**PAS DE DOCUMENTATION** sur l'alignement 64KB.

**Correspondance:** GaTmaNnes a découvert l'alignement 64KB en avril 2026. 1bit n'a pas documenté cette découverte.

---

## PREUVE 6 : Sources Référencées

### Document GaTmaNnes (13 avril 2026):

```
Cross-referenced sources (all open source):
- [xdna-driver](https://github.com/amd/xdna-driver) — descriptor / submission structures
- [XRT (Xilinx/XRT)](https://github.com/Xilinx/XRT) — BO allocation + memory flags (xrt_mem.h)
- [llvm-project (amd fork)](https://github.com/amd/llvm-project) — implied buffer/layout constraints
- [mlir-aie](https://github.com/Xilinx/mlir-aie) — AIE tiling and data movement model
- [Triton-XDNA](https://github.com/amd/Triton-XDNA) — kernel → runtime mapping behavior
- [IRON architecture docs](https://github.com/amd/IRON) — high-level data movement model
```

**Correspondance:** GaTmaNnes a documenté les sources en avril 2026. 1bit utilise les mêmes sources sans les documenter.

---

## CHRONOLOGIE

| Date | Événement | Preuve |
|------|-----------|--------|
| **13 avril 2026** | GaTmaNnes documente xrt_coreutil.dll, BO, descriptors, memory flags | https://github.com/gatman45/Npu-amd |
| **5 août 2026** | 1bit admet "no Windows NPU shim" | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1504 |
| **4 septembre 2026** | 1bit publie du code utilisant xrt_coreutil | https://github.com/1bit-MONSTER/1bit-MONSTER/commit/727373a |
| **12 septembre 2026** | 1bit accuse GaTmaNnes de vol | Discord |
| **14 septembre 2026** | 1bit admet "I don't have any proof" | Discord |

---

## CONCLUSION

**GaTmaNnes a documenté les connaissances sur les drivers XRT en avril 2026.**

**1bit utilise les mêmes drivers en septembre 2026.**

**GaTmaNnes a découvert des choses que 1bit n'a PAS documentées:**
- Memory flags 0x17
- 64KB alignment
- Descriptor submission patterns

**C'est la preuve que le travail de GaTmaNnes est ORIGINAL et ANTÉRIEUR.**

---

## FICHIERS DE PREUVE

| Fichier | Contenu |
|---------|---------|
| `captures_web/gatman45_Npu-amd.md` | Document complet d'avril 2026 |
| `captures_web/1bit_build_npu.sh.md` | Code 1bit utilisant xrt_coreutil |
| `captures_web/1bit_zaya_decode.cpp.md` | Code 1bit utilisant xrt::bo, xrt::kernel |
| `correspondances_drivers.md` | Correspondances détaillées |
| `DOSSIER_COMPLET.md` | Dossier complet de preuves |

---

**Preuve sauvegardée le 17 septembre 2026**
