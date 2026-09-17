# CHRONOLOGIE COMPLÈTE DES PREUVES — GaTmaNnes vs 1bit.MONSTER

**Date de compilation:** 17 septembre 2026
**Objet:** Établir l'antériorité des recherches XDNA2 NPU et les contradictions de 1bit.MONSTER

---

## TABLE DES MATIÈRES

1. [Chronologie des événements](#chronologie)
2. [Preuves d'antériorité de GaTmaNnes](#preuves-anteriorite)
3. [Contradictions de 1bit](#contradictions)
4. [Documents à sauvegarder](#documents)
5. [Instructions d'archivage](#archivage)

---

<a id="chronologie"></a>
## 1. CHRONOLOGIE DES ÉVÉNEMENTS

### 23 juillet 2026 — Travail original de GaTmaNnes
- **Événement:** GaTmaNnes ouvre l'Issue #636 sur FastFlowLM
- **Preuve:** https://github.com/ROCm/FastFlowLM/issues/636
- **Contenu:** Analyse de performance XDNA2 NPU sur Windows
- **Auteur:** gatman45 (GaTmaNnes)
- **Importance:** PREUVE D'INDÉPENDANCE — travail daté de juillet 2026

### 4 septembre 2026 — Publication publique
- **Heure:** 13:26
- **Message de GaTmaNnes:** "I have been working on AMD XDNA2 / Ryzen AI NPU execution on Windows for almost a year, and I am now looking for people who can help push this further."
- **Preuve:** Message Discord #general
- **Importance:** Annonce publique du travail indépendant

### 4 septembre 2026 — Création du dépôt
- **Heure:** 18:01:24Z
- **Événement:** Création du dépôt GaTmaNnes/xdna2-
- **Preuve:** GitHub API (created: 2026-09-04T18:01:24Z)
- **Importance:** Horodatage GitHub vérifiable

### 5 septembre 2026 — Collaboration initiée
- **Heure:** 04:09
- **Message de 1bit:** "This is close to home — I've been working the same stack from the Linux side."
- **Message de 1bit:** "The offer: independent validation, not belief."
- **Message de 1bit:** "Happy to compare notes."
- **Preuve:** Message Discord #general
- **Importance:** 1bit RECONNAÎT le travail de GaTmaNnes et propose une collaboration

### 5 septembre 2026 — Partage technique
- **Heure:** 18:46
- **Action:** GaTmaNnes partage son analyse technique complète (35 Ko)
- **Titre:** "FULL CROSS-VALIDATED ANALYSIS — NaN / FlowKV / QKV16 / INT4 8-column failure"
- **Contenu:** Logs, offsets DMA, analyse de géométrie, tests INT4, comportement FlowKV
- **Preuve:** Message Discord #general
- **Importance:** Partage de connaissances techniques indépendantes

### 5 septembre 2026 — Validation par 1bit
- **Heure:** 22:31
- **Message de 1bit:** "Read the full cross-validation end to end — agreed."
- **Message de 1bit:** "The two-failure split is right."
- **Message de 1bit:** "INT4 attention-out GEMV is the first catastrophic event."
- **Message de 1bit:** "Shape-dependence points at a geometry-contract bug."
- **Preuve:** Message Discord #general
- **Importance:** 1bit VALIDE entièrement le travail de GaTmaNnes

### 5 septembre 2026 — Document de collaboration
- **Action:** 1bit rédige le "XDNA2 INT4 GEMV Cross-Validation — Collaboration Record"
- **Contenu:** "gatman45 has spent ~1 year working the stack… Windows-side XDNA2… reverse-engineering."
- **Preuve:** Document Discord
- **Importance:** 1bit reconnaît officiellement l'antériorité de GaTmaNnes

### 6 septembre 2026 — Offre supplémentaire
- **Heure:** 11:48
- **Message de GaTmaNnes:** "can share my previous XDNA2/AIE reports and experimental notes if useful."
- **Heure:** 12:14
- **Message de GaTmaNnes:** "noticed #2105… relevant to some of my earlier XDNA2/AIE work."
- **Preuve:** Message Discord #general
- **Importance:** GaTmaNnes continue à contribuer

### 8 septembre 2026 — Lien vers travail original
- **Heure:** 21:42
- **Message de GaTmaNnes:** "https://github.com/ROCm/FastFlowLM/issues/636"
- **Preuve:** Message Discord #general
- **Importance:** Référence à son travail de juillet 2026

### 9 septembre 2026 — REVIREMENT DE 1bit
- **Action:** 1bit rédige le "MD DEVELOPER NOTICE — UNLICENSED PUBLIC REPO REDISTRIBUTING XDNA2 NPU INFERENCE STACK ARTIFACTS"
- **Contenu:** Accuse GaTmaNnes de redistribuer du code sans licence
- **Preuve:** Document amd-dev-xdna2-license-notice.txt
- **Importance:** CONTRADICTION MAJEURE — 4 jours après avoir validé le travail

### 12 septembre 2026 — Accusations publiques
- **Heure:** 14:40
- **Message de 1bit:** "i'll be honest dude, then go out and find your research and stop stealing my knowledge and claiming it as your own. That repo is all my research not yours."
- **Preuve:** Message Discord #general
- **Importance:** Accusation publique SANS preuve

### 14 septembre 2026 — Demande de preuves
- **Heure:** 10:39
- **Message de GaTmaNnes:** "You accused me of 'stealing your knowledge' and said that my repository was 'all your research, not yours.' I've asked several times what specific code, document, experiment, result, or discovery you believe is yours."
- **Preuve:** Message Discord #general
- **Importance:** Demande légitime de preuves spécifiques

### 14 septembre 2026 — Réponse de 1bit
- **Heure:** 10:50
- **Message de 1bit:** "I couldn't give a shit if you use my knowledge or not dude."
- **Message de 1bit:** "My agent just did a broad overview of your repo dude."
- **Preuve:** Message Discord #general
- **Importance:** 1bit admet l'absence de preuves techniques

### 14 septembre 2026 — Abandon de 1bit
- **Heure:** 17:09
- **Message de 1bit:** "listen dude, don't know what you are trying to accomplish, I told you don't care anymore. have fun."
- **Preuve:** Message Discord #general
- **Importance:** Abandon sans pouvoir fournir de preuves

---

<a id="preuves-anteriorite"></a>
## 2. PREUVES D'INDÉPENDANCE DE GATMANNES

### Preuve 1: Travail antérieur documenté
- **Document:** "Optimisation de l'inference LLM sur NPU XDNA2"
- **Date:** Juillet 2026
- **Lien:** https://github.com/GaTmaNnes/RAPPORT-TECHNIQUE-Optimisation-de-l-inference-LLM-sur-NPU-XDNA2
- **Importance:** Preuve d'antériorité sur juillet 2026

### Preuve 2: Environnement Windows
- **Système:** Windows 11 Pro (Build 26200)
- **Matériel:** AMD Ryzen AI 9 365 (Strix Point)
- **Logiciel:** FLM v0.9.45, XRT, NPU driver
- **Importance:** Travail indépendant sur Windows (pas Linux)

### Preuve 3: Propre dépôt GitHub
- **URL:** https://github.com/GaTmaNnes/xdna2-
- **Créé:** 2026-09-04T18:01:24Z
- **Commits:** 24 commits
- **Importance:** Horodatage GitHub vérifiable

### Preuve 4: Propre issue FastFlowLM
- **URL:** https://github.com/ROCm/FastFlowLM/issues/636
- **Date:** 23 juillet 2026
- **Auteur:** gatman45
- **Importance:** Travail public daté de juillet 2026

### Preuve 5: Propres commits locaux
- **Source:** MANIFEST.md du dépôt
- **Commits cités:**
  - f3best emitter: 42178241db02648c3d54438c5f58b4b265809662 (13/08/2026)
  - ggml-xdna backend: dae0a1cefe6287ab65d49ebe94e5dbe5e36773cf (02/09/2026)
  - IRON windows: 0efa9e9fd2e53b3cb4fb3bfd179c739bf684718a (01/09/2026)
- **Importance:** Commits non présents chez 1bit

### Preuve 6: Collaboration reconnue
- **Document:** Collaboration Record de 1bit
- **Contenu:** "gatman45 has spent ~1 year working the stack… Windows-side XDNA2… reverse-engineering."
- **Importance:** 1bit reconnaît officiellement l'antériorité

### Preuve 7: Validation externe
- **Source:** FastFlowLM Issue #710 (bong-water-water-bong)
- **Référence:** "Reference: #636 (Windows, v0.9.45 — same 'no persistent state / dispatch granularity' theme)"
- **Importance:** Autre chercheur cite GaTmaNnes comme référence

---

<a id="contradictions"></a>
## 3. CONTRADICTIONS DE 1BIT

### Contradiction n°1: "Impossible sur Windows" → "J'ai tout reverse en 4 jours"

| Date | Déclaration de 1bit |
|------|---------------------|
| 5 septembre | Reconnaît le travail de GaTmaNnes sur Windows |
| 9 septembre | Rédige un avertissement contre le dépôt |
| 14 septembre | Prétend avoir "tout reverse-engineered" |

**Question:** Comment 1bit est-il passé de "je reconnais ton travail" à "tout est le mien" en 4 jours ?

### Contradiction n°2: Accusation sans preuves

**1bit affirme:** "That repo is all my research not yours"
**1bit admet:** "My agent just did a broad overview of your repo"
**Fait:** Aucun diff, aucun commit, aucune ligne de code précise n'a été fournie.

### Contradiction n°3: Document du 9 septembre

**Le document de 1bit contient:**
"Conclusion: this is not a fork or copy of 1bit-MONSTER code. It is the author's own Windows work"

**Fait:** 1bit a écrit noir sur blanc que le travail est indépendant, puis l'a accusé publiquement de vol 3 jours plus tard.

### Contradiction n°4: "Reverse-engineered in 4 days"

**README de 1bit:** "NPU (XDNA 2, reverse-engineered in 4 days — the story)"
**Réalité:** GaTmaNnes a publié le 4 septembre, 1bit a validé le 5 septembre, et le 9 septembre il a rédigé un avertissement. Les 4 jours correspondent à la période où 1bit a lu et utilisé le travail de GaTmaNnes, pas à une rétro-conception indépendante.

---

<a id="documents"></a>
## 4. DOCUMENTS À SAUVEGARDER

### Documents critiques
1. **amd-dev-xdna2-license-notice.txt** — Document du 9 septembre de 1bit
2. **Collaboration Record** — Document de collaboration du 5 septembre
3. **MANIFEST.md** — Preuve des commits locaux de GaTmaNnes
4. **ATTRIBUTION.md** — Crédits et références

### Messages Discord clés
1. Message du 4 septembre (13:26) — Annonce initiale
2. Messages du 5 septembre (04:09, 18:46, 22:31) — Collaboration
3. Messages du 12 septembre (14:40) — Accusations
4. Messages du 14 septembre (10:39, 10:50, 17:09) — Demande et abandon

### Captures d'écran à prendre
1. Message du 4 septembre avec horodatage
2. Message du 5 septembre avec horodatage
3. Document de collaboration
4. MD DEVELOPER NOTICE
5. Messages du 12 septembre
6. Messages du 14 septembre

---

<a id="archivage"></a>
## 5. INSTRUCTIONS D'ARCHIVAGE

### Étape 1: Sauvegarder localement
✅ Fichiers créés dans C:\Users\videl\Pictures\discord\PREUVES_XDNA2\

### Étape 2: Archiver sur archive.today
1. Aller sur https://archive.today/
2. Pour chaque URL:
   - https://github.com/GaTmaNnes/xdna2-
   - https://github.com/ROCm/FastFlowLM/issues/636
   - https://github.com/ROCm/FastFlowLM/issues/710
   - https://github.com/1bit-MONSTER/1bit-MONSTER
3. Coller l'URL dans le champ "My URL is a living page"
4. Cliquer "save"
5. Noter l'URL d'archive générée

### Étape 3: Archiver sur Wayback Machine
1. Aller sur https://web.archive.org/
2. Cliquer "Save Page Now"
3. Coller l'URL
4. Attendre la capture
5. Noter l'URL d'archive générée

### Étape 4: Sauvegarder les messages Discord
1. Ouvrir DiscordChatExporter
2. Exporter le canal #general
3. Sélectionner la période du 4 au 14 septembre 2026
4. Exporter en HTML et JSON
5. Sauvegarder dans C:\Users\videl\Pictures\discord\PREUVES_XDNA2\discord\

### Étape 5: Vérifier les archives
1. Vérifier que chaque archive est accessible
2. Copier les URLs d'archive dans CHRONOLOGIE_PREUVES.md
3. Conserver une copie de chaque archive

---

## RÉSUMÉ DES PREUVES

| Preuve | Date | Source | Importance |
|--------|------|--------|------------|
| Issue #636 FastFlowLM | 23 juillet 2026 | GitHub | Travail original |
| Annonce Discord | 4 septembre 2026 | Discord | Publication publique |
| Création dépôt | 4 septembre 2026 | GitHub | Horodatage |
| Collaboration 1bit | 5 septembre 2026 | Discord | Validation |
| Document 35 Ko | 5 septembre 2026 | Discord | Partage technique |
| MD DEVELOPER NOTICE | 9 septembre 2026 | Document | Contradiction |
| Accusations | 12 septembre 2026 | Discord | Absence de preuves |
| Abandon 1bit | 14 septembre 2026 | Discord | Pas de preuves |

---

**Conclusion:** La chronologie prouve que GaTmaNnes a un travail indépendant antérieur à juillet 2026, que 1bit a validé ce travail le 5 septembre, et que les accusations du 12 septembre sont sans fondement.

---

**Document compilé le 17 septembre 2026**
**Statut:** PREUVE COMPLÈTE
