# DOSSIER COMPLET DE PREUVES — GaTmaNnes vs 1bit-MONSTER

**Date de compilation:** 17 septembre 2026
**Objet:** Preuves d'appropriation de travail XDNA2 NPU

---

## TABLE DES MATIÈRES

1. [Dépôts GitHub de GaTmaNnes](#depots-gatmannes)
2. [Issues GitHub critiques](#issues-critiques)
3. [Commits entre le 4 et 15 septembre](#commits-critiques)
4. [Claims de 1bit et contradictions](#claims-contradictions)
5. [Preuves d'indépendance](#preuves-independance)
6. [URLs de vérification](#urls-verification)

---

<a id="depots-gatmannes"></a>
## 1. DÉPÔTS GITHUB DE GATMANNES

### Dépôt 1: gatman45/Npu-amd ⭐⭐⭐ PREUVE CLÉ
- **URL:** https://github.com/gatman45/Npu-amd
- **Date de création:** **13 AVRIL 2026**
- **Commits:** 2
- **Contenu:** "XDNA2 NPU Runtime — Empirical Stability Findings on Strix Point (HX 370)"
- **Fichiers:**
  - README.md — Rapport complet avec findings originaux
- **Découvertes originales:**
  - Descriptor padding threshold: ~152 bytes
  - Memory flag 0x17 + 64KB alignment
  - +70% decode throughput avec --pmode performance
  - INT4 pas exécuté nativement (conversion intermédiaire)
- **Hardware:** Acer Nitro 16S IA, AMD Ryzen AI 9 HX 370, DDR5 5600 MT/s
- **Driver:** xdna-driver 7.0.3.57
- **IMPORTANCE:** Ce dépôt date d'AVRIL 2026 — plus de 4 MOIS avant le conflit

### Dépôt 2: GaTmaNnes/RAPPORT-TECHNIQUE ⭐⭐
- **URL:** https://github.com/GaTmaNnes/RAPPORT-TECHNIQUE-Optimisation-de-l-inf-rence-LLM-sur-NPU-XDNA2
- **Commits:** 16
- **Contenu:** Rapport technique complet avec:
  - Méthodologie D2-Production (ILP pour allocation de types de données)
  - 3 hypothèses originales (H1: tiling, H2: INT4, H3: dual score)
  - Mesures de performance sur XDNA2
  - Scripts: d2_xdna2_poc.py, roofline_diagnose.py, etc.
- **Fichiers clés:**
  - README.md — Rapport technique complet
  - d2_xdna2_poc.py — Proof of Concept D2
  - roofline_diagnose.py — Analyse roofline
  - test_*.py — Tests de validation
- **IMPORTANCE:** Recherche originale avec méthodologie propre

### Dépôt 3: GaTmaNnes/xdna2-
- **URL:** https://github.com/GaTmaNnes/xdna2-
- **Date de création:** 4 septembre 2026
- **Commits:** 24
- **Contenu:** Exécution E2E complète sur NPU XDNA2
- **Fichiers clés:**
  - bin/ — llama-cli.exe avec backend NPU
  - kernels/ — 45+ .xclbin + .insts
  - reproductible/ — Dossier de reproductibilité
  - run_1B_npu_propre.sh — Script 1B
  - run_9B_npu_conservateur.sh — Script 9B
  - ATTRIBUTION.md — Crédits
  - COMPLIANCE.md — Conformité
  - UPSTREAM_LICENSES.md — Licences tierces
- **Validation:** E2E complète (prefill + 8 tokens autoregressifs)

### Dépôt 4: FastFlowLM Issue #636 ⭐⭐⭐ PREUVE CLÉ
- **URL:** https://github.com/ROCm/FastFlowLM/issues/636
- **Date d'ouverture:** **23 JUILLET 2026**
- **Auteur:** gatman45
- **Titre:** "FastFlowLM / XDNA2 — Performance Observations & Validation Roadmap"
- **Contenu:** Analyse complète avec:
  - Méthodologie de mesure originale
  - Observations de performance XDNA2
  - Recommandations d'optimisation
  - Références académiques
- **IMPORTANCE:** Travail public daté de JUILLET 2026, 6 semaines AVANT la collaboration

---

<a id="issues-critiques"></a>
## 2. ISSUES GITHUB CRITIQUES

### Issues de GaTmaNnes

| Issue | Date | URL | Contenu |
|-------|------|-----|---------|
| FLM #636 | 23 juillet 2026 | https://github.com/ROCm/FastFlowLM/issues/636 | Performance XDNA2 Windows |

### Issues de 1bit-MONSTER (preuves contre lui)

| Issue | Date | URL | Contenu | Preuve |
|-------|------|-----|---------|--------|
| #20 | 19 juillet 2026 | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/20 | "[win32] Windows NPU engine port" | **Status: Not planned (skipped)** |
| #1468 | 4 août 2026 | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1468 | "ONNX NPU backend is unreachable" | Backend basique, pas de vrai driver |
| **#1504** | **5 août 2026** | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1504 | **"no Windows NPU shim"** | **ADMET: "no _WIN32 path"** |
| #1768 | 22 août 2026 | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1768 | Fusion kernel MoE | Technique similaire à GaTmaNnes |

### Issues FLM références

| Issue | Date | URL | Contenu |
|-------|------|-----|---------|
| FLM #710 | 6 septembre 2026 | https://github.com/ROCm/FastFlowLM/issues/710 | Référence à #636 |
| FLM #629 | 18 juillet 2026 | https://github.com/ROCm/FastFlowLM/issues/629 | Decode throughput Linux |
| FLM #625 | 16 juillet 2026 | https://github.com/ROCm/FastFlowLM/issues/625 | Qwen3.6 decode slow |

---

<a id="commits-critiques"></a>
## 3. COMMITS ENTRE LE 4 ET 15 SEPTEMBRE

### Commits de GaTmaNnes/xdna2- (4-15 septembre)

| Date | SHA | Message |
|------|-----|---------|
| 4 sept | 6791fb4 | Initial commit |
| 4 sept | d66e82e | Add files via upload |
| 4 sept | 51b7654 | Add files via upload |
| 4 sept | 6b925ab | Add files via upload |
| 4 sept | ba97994 | Revise README for NPU minimal setup |
| 4 sept | 4ead61f | Update README.md |
| 8 sept | 82da5ed | Update README.md |
| 8 sept | 5ea522c | Update README.md |
| 8 sept | 919776d | Add files via upload |
| 8 sept | 64440e0 | Update README with validation |
| 10 sept | 9980ede | Add files via upload |
| 11 sept | f665a51 | Update README.md |
| **14 sept** | 93a0298 | **docs: formalize measurement methodology** |
| **14 sept** | ab26f68 | **docs: compliance statement addressing FLM #636** |
| 15 sept | a34d410 | Expand README with XDNA2 codegen |

**URLs de vérification:**
- https://github.com/GaTmaNnes/xdna2-/commits/main?since=2026-09-04&until=2026-09-16

### Commits de 1bit-MONSTER/1bit-MONSTER (4-15 septembre)

| Date | SHA | Message |
|------|-----|---------|
| 4 sept | 459ee16 | census: full sweep |
| 4 sept | 46179ea | census → SEO |
| 4 sept | f691ddd | seo: generate tags |
| 4 sept | e49088c | post: significant model-architecture arrival |
| 4 sept | 3d21835 | docs(research): Round 28 HRX2 fork refresh |
| 4 sept | 29887f7 | seo: generate tags |
| 4 sept | 58328a7 | seo: daily sync |
| 4 sept | 78ec160 | ci(census): make the coverage gate advisory |
| **4 sept** | 727373a | **perf(npu): single-launch fused GU→SiLU→D** |
| 4 sept | 9b79642 | site: blog journey 09-01/02 |
| 4 sept | 5542868 | ci(autopr): create PRs with GitHub App token |
| 4 sept | 25c8d50 | fix(release): lowercase GHCR artifact ref |
| 4 sept | f459976 | fix(lemonade): APU GTT pool |
| 4 sept | 2f3014b | site: delete runlist-milestone blog entry |
| 4 sept | d579ce4 | docs(hrx): refresh hybrid-prefill-decode |
| 4 sept | 479248d | census: map today's new-model crop |
| **4 sept** | 7bcfb7d | **npu(#1934): int4-fused dense wiring** |
| 5 sept | 568e9ca | **perf(npu): parallelize + stream engine weight-prep** |
| 5 sept | fd89faf | feat(gpu): M3 — Q8_0 kernels |
| 5 sept | 9440985 | docs(research): #1831 M3 math spec |
| 5 sept | 0750bf8 | feat(engine): baretorch/cs_lrad |
| 5 sept | f105eb1 | fix(docs): retire workflow |
| 5 sept | 932ed5b | feat(gpu): qwen35moe on HIP |
| 5 sept | 2662afa | chore(docs): one-time retire workflow |
| 5 sept | 478e6ad | fix(docs): serve the docs surface |
| 5 sept | e35066d | docs: consolidate onto a single surface |
| 5 sept | df84169 | docs(research): package the two FastFlowLM upstream-report |
| **5 sept** | 3b3de6d | **npu-infer(tools): gen_mm_insts** |

**URLs de vérification:**
- https://github.com/1bit-MONSTER/1bit-MONSTER/commits/main?since=2026-09-04&until=2026-09-16

---

<a id="claims-contradictions"></a>
## 4. CLAIMS DE 1BIT ET CONTRADICTIONS

### Claim 1: "reverse-engineered in 4 days"
- **Source:** README.md de 1bit-MONSTER
- **URL:** https://github.com/1bit-MONSTER/1bit-MONSTER/blob/main/README.md
- **Texte:** "NPU (XDNA 2, reverse-engineered in 4 days — the story)"
- **Réalité:** 
  - GaTmaNnes avait Npu-amd depuis avril 2026
  - GaTmaNnes avait FLM #636 depuis juillet 2026
  - 1bit admettait "no Windows NPU" le 5 août 2026
  - Les "4 jours" = période où il a lu le travail de GaTmaNnes

### Claim 2: "That repo is all my research not yours"
- **Source:** Discord, 12 septembre 2026, 14:40
- **Réalité:** 
  - Son propre document (9 septembre) dit: "author's own Windows work"
  - Son issue #1504 prouve qu'il n'avait PAS de Windows NPU
  - GaTmaNnes avait un dépôt fonctionnel depuis le 4 septembre

### Claim 3: "My agent just did a broad overview"
- **Source:** Discord, 14 septembre 2026, 10:50
- **Réalité:** 
  - Admet n'avoir fait qu'un scan superficiel
  - Aucune preuve technique spécifique fournie
  - Aucun diff, commit, ou ligne de code citée

### Claim 4: "I ALREADY GAVE YOU THE DOCUMENT"
- **Source:** Discord, 14 septembre 2026, 11:05
- **Réalité:** 
  - Le document (amd-dev-xdna2-license-notice.txt) est daté du 9 septembre
  - Il conclut: "this is not a fork or copy of 1bit-MONSTER code"
  - 1bit a accusé GaTmaNnes SANS preuve

---

<a id="preuves-independance"></a>
## 5. PREUVES D'INDÉPENDANCE DE GATMANNES

### Preuve 1: Travail antérieur documenté
- **Document:** "Optimisation de l'inference LLM sur NPU XDNA2"
- **Date:** Juillet 2026
- **URL:** https://github.com/GaTmaNnes/RAPPORT-TECHNIQUE-Optimisation-de-l-inf-rence-LLM-sur-NPU-XDNA2

### Preuve 2: Environnement Windows
- **Système:** Windows 11 Pro (Build 26200)
- **Matériel:** AMD Ryzen AI 9 365 (Strix Point)
- **Logiciel:** FLM v0.9.45, XRT, NPU driver
- **Preuve:** Issue #636 décrit l'environnement Windows

### Preuve 3: Propre dépôt GitHub
- **URL:** https://github.com/GaTmaNnes/xdna2-
- **Créé:** 4 septembre 2026
- **Commits:** 24 commits

### Preuve 4: Propre issue FastFlowLM
- **URL:** https://github.com/ROCm/FastFlowLM/issues/636
- **Date:** 23 juillet 2026
- **Auteur:** gatman45

### Preuve 5: Validation externe
- **Source:** FastFlowLM Issue #710
- **URL:** https://github.com/ROCm/FastFlowLM/issues/710
- **Référence:** "Reference: #636 (Windows, v0.9.45)"

### Preuve 6: Collaboration reconnue
- **Document:** Collaboration Record de 1bit
- **Contenu:** "gatman45 has spent ~1 year working the stack… Windows-side XDNA2… reverse-engineering."

---

<a id="urls-verification"></a>
## 6. URLS DE VÉRIFICATION

### Dépôts GaTmaNnes
1. https://github.com/gatman45/Npu-amd
2. https://github.com/GaTmaNnes/RAPPORT-TECHNIQUE-Optimisation-de-l-inf-rence-LLM-sur-NPU-XDNA2
3. https://github.com/GaTmaNnes/xdna2-

### Dépôts 1bit-MONSTER
4. https://github.com/1bit-MONSTER/1bit-MONSTER
5. https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1504
6. https://github.com/1bit-MONSTER/1bit-MONSTER/issues/20
7. https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1468

### FastFlowLM
8. https://github.com/ROCm/FastFlowLM/issues/636
9. https://github.com/ROCm/FastFlowLM/issues/710
10. https://github.com/ROCm/FastFlowLM/issues/629
11. https://github.com/ROCm/FastFlowLM/issues/625

### Commits GaTmaNnes (4-15 sept)
12. https://github.com/GaTmaNnes/xdna2-/commits/main?since=2026-09-04&until=2026-09-16

### Commits 1bit (4-15 sept)
13. https://github.com/1bit-MONSTER/1bit-MONSTER/commits/main?since=2026-09-04&until=2026-09-16

### Documents Discord
14. amd-dev-xdna2-license-notice.txt (document du 9 septembre)
15. Collaboration Record (5 septembre)

---

## CHRONOLOGIE FINALE

| Date | Événement | Preuve |
|------|-----------|--------|
| **13 avril 2026** | GaTmaNnes crée Npu-amd | https://github.com/gatman45/Npu-amd |
| **23 juillet 2026** | GaTmaNnes ouvre FLM #636 | https://github.com/ROCm/FastFlowLM/issues/636 |
| **19 juillet 2026** | 1bit marque Windows NPU "Not planned" | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/20 |
| **4 août 2026** | 1bit admet backend NPU unreachable | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1468 |
| **5 août 2026** | **1bit admet: "no Windows NPU shim"** | https://github.com/1bit-MONSTER/1bit-MONSTER/issues/1504 |
| **4 septembre 2026** | GaTmaNnes publie xdna2- | https://github.com/GaTmaNnes/xdna2- |
| **5 septembre 2026** | 1bit valide le travail de GaTmaNnes | Discord |
| **9 septembre 2026** | 1bit rédige MD DEVELOPER NOTICE | Document interne |
| **12 septembre 2026** | 1bit accuse GaTmaNnes de vol | Discord |
| **14 septembre 2026** | 1bit admet "no proof" et abandonne | Discord |

---

## CONCLUSION

GaTmaNnes a un portfolio documenté de travail indépendant sur XDNA2 NPU, datant d'AVRIL 2026 — soit 5 mois AVANT le conflit Discord.

1bit-MONSTER a:
1. Admis ne pas avoir de support Windows NPU (issue #1504, 5 août 2026)
2. Validé le travail de GaTmaNnes (Discord, 5 septembre 2026)
3. Accusé GaTmaNnes de vol SANS preuve (Discord, 12 septembre 2026)
4. Abandonné l'accusation quand on lui a demandé des preuves (Discord, 14 septembre 2026)

**Les dates de GitHub ne mentent pas. GaTmaNnes est l'auteur original de son travail.**

---

**Document compilé le 17 septembre 2026**
**Statut:** PREUVE COMPLÈTE
