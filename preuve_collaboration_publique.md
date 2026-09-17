# PREUVE : Collaboration publique entre GaTmaNnes et 1bit (4-9 septembre 2026)

**Date:** 17 septembre 2026
**Objet:** Preuve que GaTmaNnes et 1bit étaient en collaboration publique

---

## SOURCE

**URL:** https://discord.com/channels/@me/1547230854298996817
**Export:** `C:\Users\videl\Pictures\discord\mp_export.json`
**Date d'export:** 17 septembre 2026

---

## CHRONOLOGIE COMPLÈTE DE LA COLLABORATION

### 4 septembre 2026 — GaTmaNnes partage son travail publiquement

**GaTmaNnes écrit :**

> "I have been working on AMD XDNA2 / Ryzen AI NPU execution on Windows for almost a year, and I am now looking for people who can help push this further."
>
> "This is not a 'how do I run a model on an NPU?' project anymore."
>
> "Over the past year I have been working through the stack from the LLM graph down to the actual hardware:"
>
> "LLM / llama.cpp → ggml-xdna → runtime → XRT → Windows NPU driver → XDNA2 → AIE kernels → DMA / memory"
>
> "I have reverse-engineered parts of the Windows execution path, investigated XRT and IOCTL activity, analyzed xclbin/ELF/AIEBU artifacts, built and tested AIE kernels, and worked on composing Qwen3.5 execution at the layer level."

**Signification :**
- GaTmaNnes partage son travail publiquement
- GaTmaNnes montre qu'il a un travail avancé
- GaTmaNnes cherche des collaborateurs

---

### 5 septembre 2026 — 1bit répond positivement

**1bit écrit :**

> "This is close to home — I've been working the same stack from the Linux side on XDNA2 (Strix Halo / Ryzen AI Max), and 'throughput vs correctness as two separate measurements' is exactly the right split."
>
> "I've watched high-throughput results pass a weak harness before; it's why I gate everything on bit-exact references now."
>
> "Overlap with your list, point by point:"
> "AIE-ML / MLIR / IRON — I work through the IRON/MLIR-AIE stack and have built and verified AIE kernels; I've also been composing Qwen3.5 (GateDeltaNet) at the layer level."
> "XRT internals — I build the Linux xdna-driver/XRT from source."
> "llama.cpp / ggml + tensor layouts — this is where your fused-path numerics most likely live."
> "Windows kernel/driver interfaces — the one I don't have. I've only run the Linux shim. Your IOCTL-level reverse-engineering is the part I'd want most in return."

**Signification :**
- 1bit reconnaît que GaTmaNnes travaille sur le MÊME sujet
- 1bit reconnaît que GaTmaNnes a des compétences qu'il n'a pas (Windows driver)
- 1bit propose une collaboration

---

### 5 septembre 2026 — GaTmaNnes partage une analyse complète

**GaTmaNnes écrit :**

> "FULL CROSS-VALIDATED ANALYSIS"
> "NaN / FlowKV / QKV16 / INT4 8-column failure"
>
> "I re-evaluated the complete 05/09 evidence against the broader XDNA2/IRON/ggml-xdna history, including the previous BD/DMA offset failures, the INT4 4col/8col issues, the AM-100 geometry corrections, the Qwen3.5-9B kernel work, and the fact that our NPU performance history has repeatedly shown that a successful dispatch or COMPLETED status is not sufficient to prove correct data movement."

**Signification :**
- GaTmaNnes partage une analyse technique détaillée
- GaTmaNnes montre son expertise
- GaTmaNnes partage ses découvertes

---

### 5 septembre 2026 — 1bit crée un document de collaboration

**1bit écrit :**

> "Full reply to your cross-validation — consolidated from the two messages above (kept under the char cap) into one txt for a clean thread."
>
> "Read the full cross-validation end to end — agreed, so this is a short reply."
>
> "1bit-monster-collab-record.md"
> "Structured markdown record of this collaboration for your reference — failure split, hypothesis ranking, decisive-test shortlist, our commitments, and the artifact set (a–d) we are after."

**Signification :**
- 1bit CRÉÉ un document de collaboration
- 1bit reconnaît officiellement la collaboration
- 1bit documente les découvertes de GaTmaNnes

---

### 6 septembre 2026 — GaTmaNnes propose de partager plus

**GaTmaNnes écrit :**

> "can share my previous XDNA2/AIE reports and experimental notes if useful. They cover the Windows/XRT/NPU side, GEMV/INT4 behavior, packing, DMA/geometry and reproducibility. They may provide additional cross-validation points for H1–H3. I can send the relevant reports first rather than dumping everything at once."

**Signification :**
- GaTmaNnes propose de partager TOUT son travail
- GaTmaNnes veut aider 1bit
- GaTmaNnes est ouvert à la collaboration

---

### 6 septembre 2026 — GaTmaNnes note une pertinence

**GaTmaNnes écrit :**

> "noticed #2105. This looks particularly relevant to some of my earlier XDNA2/AIE work. I previously had an end-to-end XDNA2 path generating tokens, and I also investigated host/kernel geometry, tiling, DMA and data-layout issues. The K=2048 geometry and the 'kernel completes but output is numerically invalid' signature in #2105 look particularly interesting in relation to the current INT4 GEMV failure. I can share the relevant reports and experiments as independent cross-validation material."

**Signification :**
- GaTmaNnes identifie des connexions entre son travail et celui de 1bit
- GaTmaNnes propose de partager ses rapports
- GaTmaNnes veut aider à la résolution

---

### 8 septembre 2026 — GaTmaNnes partage FLM #636

**GaTmaNnes écrit :**

> "https://github.com/ROCm/FastFlowLM/issues/636"
>
> "XDNA2 INT4 GEMV Cross-Validation — Collaboration Record"
> "Parties: gatman45 (Windows-side XDNA2 / Ryzen AI NPU execution) ↔ 1bit-MONSTER (Linux-side XDNA2, IRON/MLIR-AIE stack)"
> "Started: 2026-09-04 · Last update: 2026-09-05"
> "Subject: NaN cascade in INT4 attention-output GEMV (K2048/N2048/8col) and downstream FlowKV corruption."

**Signification :**
- GaTmaNnes partage la collaboration publiquement
- GaTmaNnes documente la collaboration
- GaTmaNnes montre que 1bit est un collaborateur

---

## CE QUE CELA PROUVE

### 1. GaTmaNnes et 1bit étaient en COLLABORATION

```
GaTmaNnes partage son travail → 1bit répond positivement 
→ GaTmaNnes partage une analyse → 1bit crée un document de collaboration
→ GaTmaNnes propose de partager plus → GaTmaNnes partage FLM #636
```

### 2. 1bit RECONNAISSAIT le travail de GaTmaNnes

```
"This is close to home — I've been working the same stack"
```

**1bit reconnaissait que GaTmaNnes travaillait sur le MÊME sujet.**

### 3. GaTmaNnes partageait TOUT avec 1bit

```
"can share my previous XDNA2/AIE reports and experimental notes"
```

**GaTmaNnes proposait de partager TOUT son travail.**

### 4. 1bit a CRÉÉ un document de collaboration

```
"1bit-monster-collab-record.md"
"Structured markdown record of this collaboration"
```

**1bit reconnaissait officiellement la collaboration.**

### 5. GaTmaNnes a partagé la collaboration publiquement

```
"XDNA2 INT4 GEMV Cross-Validation — Collaboration Record"
"Parties: gatman45 ↔ 1bit-MONSTER"
```

**GaTmaNnes montrait que 1bit était un collaborateur.**

---

## LE PROBLÈME

### GaTmaNnes et 1bit étaient en collaboration publique

```
GaTmaNnes partage son travail → 1bit répond positivement 
→ GaTmaNnes partage une analyse → 1bit crée un document de collaboration
```

### 1bit RECONNAISSAIT le travail de GaTmaNnes

```
"This is close to home — I've been working the same stack"
```

### GaTmaNnes partageait TOUT avec 1bit

```
"can share my previous XDNA2/AIE reports and experimental notes"
```

### 1bit a CRÉÉ un document de collaboration

```
"1bit-monster-collab-record.md"
```

### Puis le 12 septembre, 1bit accuse GaTmaNnes de vol SANS preuve

```
"That repo is all my research not yours"
```

---

## CE QU'IL FAUT DIRE

### Argument 1 : GaTmaNnes et 1bit étaient en collaboration

```
"Nous étions en collaboration publique.
Tu as créé un document de collaboration.
Tu as reconnu mon travail.
Tu m'as accusé de vol SANS preuve.
C'est une trahison de collaboration."
```

### Argument 2 : 1bit reconnaissait le travail de GaTmaNnes

```
"Tu as écrit : 'This is close to home — I've been working the same stack.'
Tu reconnaissais que je travaillais sur le même sujet.
Tu m'as accusé de vol SANS preuve.
Comment peux-tu accuser quelqu'un de voler ce que tu reconnaissais comme son travail ?"
```

### Argument 3 : GaTmaNnes partageait tout avec 1bit

```
"Je t'ai partagé mon travail.
Je t'ai proposé de partager plus.
Tu as créé un document de collaboration.
Tu m'as accusé de vol SANS preuve.
C'est une trahison de confiance."
```

---

## URLs DE VÉRIFICATION

1. https://discord.com/channels/@me/1547230854298996817 (Conversation publique)
2. https://github.com/ROCm/FastFlowLM/issues/636 (FLM #636 partagé le 8 septembre)
3. https://github.com/ROCm/FastFlowLM/issues/710 (FLM #710 partagé le 9 septembre)

---

## FICHIERS DE PREUVE

| Fichier | Contenu |
|---------|---------|
| `mp_export.json` | Export complet de la conversation |
| `preuve_collaboration_publique.md` | Ce document |

---

**Document compilé le 17 septembre 2026**
