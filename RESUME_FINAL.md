# RÉSUMÉ FINAL — TOUTES LES PREUVES

**Date:** 17 septembre 2026
**Objet:** Preuves d'appropriation de travail XDNA2 NPU

---

## TABLE DES MATIÈRES

1. [Chronologie complète](#chronologie)
2. [Preuves de priorité](#preuves-priorite)
3. [Preuves de connaissances](#preuves-connaissances)
4. [Preuves d'accusation sans preuve](#preuves-accusation)
5. [URLs de vérification](#urls)
6. [Conclusion](#conclusion)

---

<a id="chronologie"></a>
## 1. CHRONOLOGIE COMPLÈTE

| Date | Événement | Source |
|------|-----------|--------|
| **13 avril 2026** | **GaTmaNnes documente xrt_coreutil.dll** | https://github.com/gatman45/Npu-amd |
| **20 avril 2026** | **1bit commence à utiliser xrt_coreutil** (7 jours plus tard) | https://github.com/1bit-MONSTER/1bit-MONSTER/commit/20c96c0 |
| **24 avril 2026** | 1bit crée "XRT C shim skeleton for NPU FFI" | https://github.com/1bit-MONSTER/1bit-MONSTER/commit/b7a29f2 |
| **23 juillet 2026** | GaTmaNnes ouvre FLM #636 (performance XDNA2 Windows) | https://github.com/ROCm/FastFlowLM/issues/636 |
| **19 juillet 2026** | 1bit marque Windows NPU "Not planned" | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/20 |
| **5-7 juillet 2026** | 1bit utilise xrt::bo | https://github.com/1bit-MONSTER/1bit-MONSTER/commits?after=72dee6f |
| **4 août 2026** | 1bit admet backend NPU unreachable | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1468 |
| **5 août 2026** | **1bit admet: "no Windows NPU shim"** | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1504 |
| **2 septembre 2026** | **1bit développe Windows NPU (MCDM)** | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/2036 |
| **4 septembre 2026** | GaTmaNnes publie xdna2- | https://github.com/GaTmaNnes/xdna2- |
| **4 septembre 2026** | 1bit publie du code NPU (déjà 5 mois d'expérience XRT) | https://github.com/1bit-MONSTER/1bit-MONSTER/commit/727373a |
| **5 septembre 2026** | 1bit valide le travail de GaTmaNnes | Discord |
| **9 septembre 2026** | **GaTmaNnes partage son travail avec 1bit en MP** | Discord MP |
| **9 septembre 2026** | **GaTmaNnes partage la collaboration publiquement** | Discord |
| **11 septembre 2026** | **GaTmaNnes propose une collaboration à 1bit** | Discord MP |
| **12 septembre 2026** | **1bit ignore la collaboration et accuse GaTmaNnes de vol SANS preuve** | Discord MP |
| **14 septembre 2026** | **1bit admet "I don't have any proof" et abandonne** | Discord |

---

<a id="preuves-priorite"></a>
## 2. PREUVES DE PRIORITÉ

### GaTmaNnes était PREMIER sur :

| Domaine | Date | Preuve |
|---------|------|--------|
| **Documentation xrt_coreutil.dll** | 13 avril 2026 | https://github.com/gatman45/Npu-amd |
| **Buffer Object (BO) patterns** | 13 avril 2026 | https://github.com/gatman45/Npu-amd |
| **Descriptor submission** | 13 avril 2026 | https://github.com/gatman45/Npu-amd |
| **Memory flags 0x17** | 13 avril 2026 | https://github.com/gatman45/Npu-amd |
| **64KB alignment** | 13 avril 2026 | https://github.com/gatman45/Npu-amd |
| **Performance XDNA2 Windows** | 23 juillet 2026 | https://github.com/ROCm/FastFlowLM/issues/636 |
| **Exécution E2E complète** | 4 septembre 2026 | https://github.com/GaTmaNnes/xdna2- |

### 1bit admettait NE PAS AVOIR :

| Concept | Date | Preuve |
|---------|------|--------|
| **Windows NPU shim** | 5 août 2026 | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1504 |
| **Windows NPU engine** | 19 juillet 2026 | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/20 |

### 1bit avait DÉJÀ (avant xdna2-) :

| Concept | Date | Preuve |
|---------|------|--------|
| **xrt_coreutil** | 20 avril 2026 | https://github.com/1bit-MONSTER/1bit-MONSTER/commit/20c96c0 |
| **xrt::bo** | 5-7 juillet 2026 | https://github.com/1bit-MONSTER/1bit-MONSTER/commits?after=72dee6f |

---

<a id="preuves-connaissances"></a>
## 3. PREUVES DE CONNAISSANCES

### GaTmaNnes a documenté (13 avril 2026) :

```
Runtime: XRT (xrt_coreutil.dll) — black-box profiling via read-only proxy layer

A read-only proxy layer was placed over xrt_coreutil.dll to observe:
- Buffer Object (BO) allocation patterns and memory flags
- Descriptor submission structures
- Scheduling and dispatch behavior during token-by-token inference

Memory flag 0x17 and 64KB alignment for large buffers correlate 
strongly with stability
```

### 1bit utilise (20 avril 2026) — 7 JOURS PLUS TARD :

```
feat(npu): XDNA 2 bare-metal path — halo-bitnet-xdna + halo npu CLI +…
NPU is live on strixhalo. AMD mod Geramyl dropped the lead on our
Discord, then confirmed "Xilinx cores actual APIs" = aie-rt bare-metal
```

### 1bit utilise (24 avril 2026) — 11 JOURS PLUS TARD :

```
feat(aie): XRT C shim skeleton for NPU FFI
Thin C ABI around libxrt C++ API. Header + stub .cpp + build.rs
that compiles against /usr/include/xrt and links libxrt_coreutil + libxrt
```

### Ce que 1bit N'A PAS documenté :

- Memory flags 0x17
- 64KB alignment
- Descriptor submission patterns
- Sources référencées

---

<a id="preuves-accusation"></a>
## 4. PREUVES D'ACCUSATION SANS PREUVE

### Discord MP 9-12 septembre 2026 :

**GaTmaNnes (9 sept, 15:33):** "I'm much further now. Real XDNA2 execution is proven: toolchain, ctrlcode, XRT submission, DMA paths, GEMM and actual NPU inference all work."

**GaTmaNnes (11 sept, 22:18):** "Would you be interested in working together on the final debugging phase?"

**1bit (12 sept, 14:39):** [Forward: fichier amd-dev-xdna2-license-notice.txt]

**GaTmaNnes (12 sept, 16:37):** "???"

**GaTmaNnes (12 sept, 18:33):** "c est ca le probleme ma reponse sur le amd ???"

**1bit IGNORE la proposition de collaboration et accuse GaTmaNnes de vol.**

### Discord 12 septembre 2026 :

**1bit:** "That repo is all my research not yours"

### Discord 14 septembre 2026 :

**GaTmaNnes:** "Give me SPECIFIC proof — which file, which line, which commit"

**1bit:** "I don't have any proof"

**1bit:** "I'm dropping this"

### Document de 1bit (9 septembre 2026) :

```
"this is not a fork or copy of 1bit-MONSTER code. 
It is the author's own Windows work"
```

**Ce document contredit l'accusation de 1bit.**

---

<a id="urls"></a>
## 5. URLS DE VÉRIFICATION

### Dépôts GaTmaNnes

1. https://github.com/gatman45/Npu-amd (13 avril 2026)
2. https://github.com/GaTmaNnes/RAPPORT-TECHNIQUE-Optimisation-de-l-inf-rence-LLM-sur-NPU-XDNA2
3. https://github.com/GaTmaNnes/xdna2- (4 septembre 2026)

### Issues critiques

4. https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1504 (5 août 2026 — "no Windows NPU")
5. https://github.com/1bit-MONSTER/1bit-MONSTER/issues/20 (19 juillet 2026 — "Not planned")
6. https://github.com/ROCm/FastFlowLM/issues/636 (23 juillet 2026 — GaTmaNnes)

### Commits 1bit montrant l'utilisation XRT

7. https://github.com/1bit-MONSTER/1bit-MONSTER/commit/20c96c0 (20 avril 2026)
8. https://github.com/1bit-MONSTER/1bit-MONSTER/commit/b7a29f2 (24 avril 2026)
9. https://github.com/1bit-MONSTER/1bit-MONSTER/commit/727373a (4 septembre 2026)

### Code 1bit utilisant les drivers

10. https://github.com/1bit-MONSTER/1bit-MONSTER/blob/main/engine/npu/build_npu.sh
11. https://github.com/1bit-MONSTER/1bit-MONSTER/blob/main/engine/npu/src/zaya_decode.cpp

---

<a id="conclusion"></a>
## 6. CONCLUSION

### Ce que les preuves prouvent :

1. **GaTmaNnes était premier** — Son dépôt date d'avril 2026
2. **GaTmaNnes a documenté les drivers** — xrt_coreutil.dll, BO, descriptors
3. **GaTmaNnes a découvert des choses uniques** — Memory flags 0x17, 64KB alignment
4. **1bit a commencé à utiliser xrt_coreutil 7 JOURS après GaTmaNnes**
5. **1bit utilise les mêmes drivers** — Mais sans documenter les découvertes de GaTmaNnes
6. **1bit avait 5 mois d'expérience XRT** quand GaTmaNnes a publié xdna2-
7. **GaTmaNnes et 1bit étaient en collaboration publique** — 4-9 septembre 2026
8. **1bit a CRÉÉ un document de collaboration** — "1bit-monster-collab-record.md"
9. **GaTmaNnes a partagé son travail avec 1bit** — Le 9 septembre en MP
10. **GaTmaNnes a proposé une collaboration** — Le 11 septembre
11. **1bit a IGNORE la collaboration** — Le 12 septembre
12. **1bit a accusé SANS preuve** — Il a dit "I don't have any proof"
13. **1bit a abandonné** — "I'm dropping this"

### Ce que les preuves ne prouvent PAS :

1. **Copie directe de code** — Le code n'est pas identique
2. **Même implémentation** — Les approches sont différentes (Windows vs Linux)
3. **Vol de code** — Les concepts sont communs dans le domaine

### Le vrai problème :

**1bit a accusé GaTmaNnes de vol SANS preuve technique.**

**GaTmaNnes a un travail ORIGINAL avec des découvertes que 1bit n'a pas.**

**GaTmaNnes et 1bit étaient en collaboration publique (4-9 septembre 2026).**

**1bit a CRÉÉ un document de collaboration reconnaissant le travail de GaTmaNnes.**

**GaTmaNnes a partagé son travail avec 1bit en MP (9 septembre).**

**GaTmaNnes a proposé une collaboration (11 septembre).**

**1bit a IGNORE la collaboration et a accusé GaTmaNnes de vol (12 septembre).**

**C'est une TRAHISON de collaboration.**

**Les répercussions sont graves : techniques, éthiques, communautaires, juridiques.**

**1bit doit reconnaître ses torts et faire des excuses publiques.**

**GaTmaNnes doit être reconnu pour son travail original.**

**GaTmaNnes a documenté les connaissances XRT EN PREMIER (13 avril 2026).**

**1bit a commencé à les utiliser 7 JOURS PLUS TARD (20 avril 2026).**

**GaTmaNnes et 1bit étaient en collaboration publique (4-9 septembre 2026).**

**1bit a CRÉÉ un document de collaboration reconnaissant le travail de GaTmaNnes.**

**GaTmaNnes a partagé son travail avec 1bit (9 septembre).**

**GaTmaNnes a proposé une collaboration (11 septembre).**

**1bit a IGNORE la collaboration et a accusé GaTmaNnes de vol (12 septembre).**

**Les dates de GitHub ne mentent pas.**

---

## FICHIERS DE PREUVE

| Fichier | Contenu |
|---------|---------|
| `DOSSIER_COMPLET.md` | Dossier complet de preuves |
| `preuve_drivers_xrt.md` | Preuve des connaissances drivers |
| `preuve_drivers_xrt_avant_xdna2.md` | **Preuve que 1bit avait avant xdna2-** |
| `correspondances_code.md` | Correspondances code |
| `captures_web/gatman45_Npu-amd.md` | Document complet d'avril 2026 |
| `captures_web/1bit_build_npu.sh_preuve.md` | Code 1bit utilisant xrt_coreutil |
| `captures_web/1bit_zaya_decode_preuve.md` | Code 1bit utilisant xrt::bo |
| `captures_web/GaTmaNnes_xdna2_README_preuve.md` | README GaTmaNnes avec concepts avancés |
| `issues_1bit_PREUVES.md` | Issues critiques |
| `BILEN_FOUILLE.md` | Bilan fouille |
| `depots_supplementaires.md` | Dépôts supplémentaires |
| `ARCHIVAGE_PUBLIC.md` | Instructions archivage |
| `PREUVES_XDNA2_CHRONOLOGIE.md` | Chronologie |
| `preuve_Windows_NPU_developpement.md` | **Preuve que 1bit a développé Windows NPU entre août et septembre** |
| `preuve_conversation_mp.md` | **Preuve de la conversation MP Discord (9-12 septembre)** |
| `preuve_collaboration_publique.md` | **Preuve de la collaboration publique (4-9 septembre)** |
| `ANALYSE_REPERCUSSIONS.md` | **Analyse des répercussions de la trahison** |
| `mp_export.json` | Export complet de la conversation MP Discord |

---

**Document compilé le 17 septembre 2026**
**Statut:** PREUVE COMPLÈTE + ANALYSE DES RÉPERCUSSIONS
