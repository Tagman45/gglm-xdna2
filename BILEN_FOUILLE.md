# BILAN DE FOUILLE COMPLÈTE — Preuves supplémentaires

**Date:** 17 septembre 2026
**Objet:** Toutes les preuves trouvées pendant la fouille

---

## 1. DÉPÔTS GITHUB DE GATMANNES (4 dépôts)

### Dépôt 1: gatman45/Npu-amd ⭐⭐⭐ PREUVE CLÉ
- **URL:** https://github.com/gatman45/Npu-amd
- **Date de création:** **13 AVRIL 2026**
- **Commits:** 2
- **Contenu:** "XDNA2 NPU Runtime — Empirical Stability Findings on Strix Point (HX 370)"
- **Hardware:** Acer Nitro 16S IA, AMD Ryzen AI 9 HX 370, DDR5 5600 MT/s
- **Découvertes originales:**
  - Descriptor padding threshold: ~152 bytes
  - Memory flag 0x17 + 64KB alignment
  - +70% decode throughput avec --pmode performance
  - INT4 pas exécuté nativement (conversion intermédiaire)
- **IMPORTANCE:** Ce dépôt date d'AVRIL 2026 — plus de 4 MOIS avant le conflit Discord

### Dépôt 2: GaTmaNnes/RAPPORT-TECHNIQUE ⭐⭐
- **URL:** https://github.com/GaTmaNnes/RAPPORT-TECHNIQUE-Optimisation-de-l-inf-rence-LLM-sur-NPU-XDNA2
- **Commits:** 16
- **Contenu:** Rapport technique complet avec:
  - Méthodologie D2-Production (ILP)
  - 3 hypothèses originales (H1: tiling, H2: INT4, H3: dual score)
  - Mesures de performance sur XDNA2
  - Scripts: d2_xdna2_poc.py, roofline_diagnose.py, etc.
- **IMPORTANCE:** Recherche originale avec méthodologie propre

### Dépôt 3: GaTmaNnes/xdna2-
- **URL:** https://github.com/GaTmaNnes/xdna2-
- **Date de création:** 4 septembre 2026
- **Commits:** 24
- **Contenu:** Exécution E2E complète sur NPU XDNA2

### Dépôt 4: FastFlowLM Issue #636 ⭐⭐⭐ PREUVE CLÉ
- **URL:** https://github.com/ROCm/FastFlowLM/issues/636
- **Date d'ouverture:** **23 JUILLET 2026**
- **Auteur:** gatman45
- **Titre:** "FastFlowLM / XDNA2 — Performance Observations & Validation Roadmap"
- **IMPORTANCE:** Travail public daté de JUILLET 2026, 6 semaines AVANT la collaboration

---

## 2. CLAIMS DE 1BIT — ANALYSE

### Claim: "NPU (XDNA 2, reverse-engineered in 4 days — the story)"
- **Source:** README.md de 1bit-MONSTER/1bit-MONSTER
- **Problème:** Les "4 jours" correspondent à la période où il a lu le travail de GaTmaNnes (5-9 septembre), pas à une rétro-conception indépendante

### Claim: "That repo is all my research not yours"
- **Source:** Discord, 12 septembre 2026, 14:40
- **Contredit par:** Son propre document (amd-dev-xdna2-license-notice.txt) qui conclut: "this is not a fork or copy of 1bit-MONSTER code. It is the author's own Windows work"

### Claim: "My agent just did a broad overview of your repo"
- **Source:** Discord, 14 septembre 2026, 10:50
- **Problème:** Admet n'avoir fait qu'un balayage superficiel, pas d'analyse technique approfondie

---

## 3. ISSUES FASTFLOWLM pertinentes

| Issue | Auteur | Date | Sujet |
|-------|--------|------|-------|
| #636 | **gatman45** | **23 juillet 2026** | Performance XDNA2 Windows |
| #710 | bong-water-water-bong | 6 septembre 2026 | Référence à #636 |
| #629 | finerik | 18 juillet 2026 | Decode throughput Linux |
| #625 | finerik | 16 juillet 2026 | Qwen3.6 decode slow |
| #242 | CuriousLocky | 16 novembre 2025 | TDR crash (référence dans #636) |

**Fait important:** Issue #710 cite explicitement #636 de GaTmaNnes comme référence:
> "Reference: #636 (Windows, v0.9.45 — same 'no persistent state / dispatch granularity' theme)"

---

## 4. RESEARCH DIRECTORY DE 1BIT

Le dossier `research/` de 1bit-MONSTER contient:
- `ws00-baseline` à `ws12-hrx-loom`
- `ws13-arch-gap-closure` (PAS `ws13-gatman45-xdna-collab`)

**Note:** La Discord conversation mentionne un dossier `research/ws13-gatman45-xdna-collab/` contenant un "Collaboration Record". Ce dossier n'est pas visible publiquement. Soit il a été supprimé, soit il est privé.

---

## 5. CHRONOLOGIE RENFORCÉE

| Date | Événement | Preuve |
|------|-----------|--------|
| **13 avril 2026** | GaTmaNnes crée `Npu-amd` | GitHub (gatman45/Npu-amd) |
| **23 juillet 2026** | GaTmaNnes ouvre Issue #636 sur FLM | GitHub (ROCm/FastFlowLM#636) |
| **4 septembre 2026** | GaTmaNnes publie `xdna2-` et annonce sur Discord | GitHub + Discord |
| **5 septembre 2026** | 1bit valide le travail de GaTmaNnes | Discord |
| **5 septembre 2026** | 1bit rédige "Collaboration Record" | Discord (non visible publiquement) |
| **9 septembre 2026** | 1bit rédige MD DEVELOPER NOTICE | Document interne |
| **12 septembre 2026** | 1bit accuse GaTmaNnes de vol | Discord |
| **14 septembre 2026** | 1bit admet "My agent just did a broad overview" | Discord |
| **14 septembre 2026** | 1bit abandonne: "I don't care anymore" | Discord |

---

## 6. PREUVES D'INDÉPENDANCE RÉCAPITULATIVES

1. **Avril 2026:** Dépôt Npu-amd avec findings originaux (descriptor padding, memory flags)
2. **Juillet 2026:** Issue FLM #636 avec analyse complète
3. **Méthodologie propre:** D2-Production, Hardware Fitness, roofline analysis
4. **Matériel identique:** Acer Nitro 16S IA, HX 370 (utilisé dans les deux cas)
5. **Documentation française:** Rapports techniques personnels
6. **Validation externe:** Issue #710 cite #636 comme référence

---

## 7. CONCLUSION DE LA FOUILLE

GaTmaNnes a un portfolio documenté de travail indépendant sur XDNA2 NPU:
- **4 dépôts GitHub** (Npu-amd, RAPPORT-TECHNIQUE, xdna2-, Issue #636)
- **Travail daté d'avril 2026** (4 mois avant le conflit)
- **Méthodologie originale** (D2-Production, Hardware Fitness)
- **Validation par la communauté** (Issue #710 cite #636)

1bit ne peut pas prétendre avoir "tout reverse en 4 jours" quand:
- GaTmaNnes avait déjà un travail public daté de juillet 2026
- Son propre document conclut que le travail est indépendant
- Il a validé le travail de GaTmaNnes le 5 septembre avant de l'accuser le 12

---

**Fouille terminée le 17 septembre 2026**
