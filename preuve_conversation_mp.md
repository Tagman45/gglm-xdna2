# PREUVE : Conversation MP Discord entre GaTmaNnes et 1bit (9-12 septembre 2026)

**Date:** 17 septembre 2026
**Objet:** Preuve que GaTmaNnes a partagé son travail avec 1bit AVANT l'accusation

---

## SOURCE

**URL:** https://discord.com/channels/@me/1547230854298996817
**Export:** `C:\Users\videl\Pictures\discord\mp_export.json`
**Date d'export:** 17 septembre 2026

---

## CHRONOLOGIE COMPLÈTE DES MP

### 9 septembre 2026 — GaTmaNnes partage son travail

| Heure | Qui | Message |
|-------|-----|---------|
| 15:03 | 1bit | Forward: fichier "two-npu-engines-at-once.md" |
| 15:23 | 1bit | "Amateur radio operator?" |
| 15:25 | GaTmaNnes | "Amator" |
| **15:27** | **GaTmaNnes** | **Partage lien xdna2- : https://github.com/GaTmaNnes/xdna2-** |
| 15:28 | 1bit | "nice" |
| 15:29 | 1bit | "When i started this adventure, Fastflow LM license was in my way of working. I stopped working on my audio project and make it my goal to get this working for non Microslop" |
| 15:30 | 1bit | "DUAL NPU engines unlocked ..." |
| **15:33** | **GaTmaNnes** | **"I'm much further now. Real XDNA2 execution is proven: toolchain, ctrlcode, XRT submission, DMA paths, GEMM and actual NPU inference all work. I'm now at B4, reverse-engineering the exact tensor packing → BD dimensions/strides → DMA geometry → tile consumption → read-set chain. The main unresolved clue is a reproducible +256-tile discrepancy. I'm testing whether it comes from packing/alignment, BD/DMA geometry, the read-set, or physical array geometry. Your 0–3/4–7 partition result gives me a very useful discriminating test: if +256 scales to +128 on half the array, that tells us a lot. I'm basically past "can we make XDNA2 compute?" — now I'm trying to understand exactly how it computes and moves the data."** |
| **17:46** | **GaTmaNnes** | **Partage FLM #710 et #636 : "il valide mes observation!"** |

### 10 septembre 2026 — GaTmaNnes partage sa roadmap

| Heure | Qui | Message |
|-------|-----|---------|
| **10:09** | **GaTmaNnes** | **Partage roadmap XDNA2 LLM détaillée :** |

```
XDNA2 LLM — ROADMAP
────────────────────────────────────────────────────────

[1] Accès NPU / runtime Windows                 ██████████ 100%
[2] Exécution GEMV/SwiGLU/QKV                  ██████████ 100%
[3] Kernel custom / ctrlcode                   ██████████ 100%
[4] Transport BO / sync / dispatch             ██████████ 100%
[5] Compréhension read-set / géométrie         ██████████ 100%*
[6] B5/B6 : contrat Q/O/G/U/D                  ██████████ 100%*
[7] Q-skip fonctionnel                         ██████████ 100%  ← NOW
[8] Correction GATE geometry                   █████████░ ~90%
[9] Mapping exact semantic → address/BD/CDO     ███████░░░ ~70%
[10] Intégration LLM 9B stable                 █████░░░░░ ~50%
[11] Optimisation orchestration                ████░░░░░░ ~40%
[12] >5 t/s all-NPU + validation bit-exact     ███░░░░░░░ ~30%
```

### 11 septembre 2026 — GaTmaNnes propose une collaboration

| Heure | Qui | Message |
|-------|-----|---------|
| 22:17 | GaTmaNnes | "hello" |
| **22:18** | **GaTmaNnes** | **"Would you be interested in working together on the final debugging phase?** |

**"We have narrowed the issue down quite a lot. The main remaining question is whether the corruption comes from the C++ SwiGLU weight packing, the fused kernel, or the XDNA2 runtime/context synchronization.**

**I can provide the current test results, logs, golden reference, and reproducible environment so we can work from the same evidence and identify the root cause rather than making speculative changes.**

**If you are interested, I would like to continue this investigation together."**

### 12 septembre 2026 — 1bit ignore la collaboration et accuse GaTmaNnes

| Heure | Qui | Message |
|-------|-----|---------|
| **14:39** | **1bit** | **Forward: fichier "amd-dev-xdna2-license-notice.txt"** |
| 16:37 | GaTmaNnes | "???" |
| 16:45 | GaTmaNnes | "j ai tous dans mon pc" |
| 17:53 | GaTmaNnes | "no rep ?" |
| 18:33 | GaTmaNnes | "c est ca le problema reponse sur le amd ???" |

---

## CE QUE CELA PROUVE

### 1. GaTmaNnes a PARTAGÉ son travail avec 1bit

**Le 9 septembre à 15:33, GaTmaNnes écrit :**

> "I'm much further now. Real XDNA2 execution is proven: toolchain, ctrlcode, XRT submission, DMA paths, GEMM and actual NPU inference all work."

**Signification :**
- GaTmaNnes a partagé ses progrès avec 1bit
- GaTmaNnes a montré qu'il avait un travail avancé
- 1bit savait que GaTmaNnes avait un travail original

### 2. GaTmaNnes a PROPOSÉ une collaboration

**Le 11 septembre à 22:18, GaTmaNnes écrit :**

> "Would you be interested in working together on the final debugging phase?"

**Signification :**
- GaTmaNnes voulait collaborer avec 1bit
- GaTmaNnes proposait de partager ses données
- GaTmaNnes voulait travailler ensemble

### 3. 1bit a IGNORE la proposition de collaboration

**Le 12 septembre à 14:39, 1bit forward un fichier de licence :**

> Forward: amd-dev-xdna2-license-notice.txt

**Signification :**
- 1bit n'a PAS répondu à la proposition de collaboration
- 1bit a partagé un fichier de licence à la place
- 1bit a ignoré GaTmaNnes

### 4. GaTmaNnes était CONFUS

**Le 12 septembre, GaTmaNnes écrit :**

> "???"
> "j ai tous dans mon pc"
> "no rep ?"
> "c est ca le probleme ma reponse sur le amd ???"

**Signification :**
- GaTmaNnes ne comprenait pas pourquoi 1bit l'ignorait
- GaTmaNnes était frustré par le silence de 1bit
- GaTmaNnes ne savait pas que 1bit allait l'accuser de vol

### 5. 1bit a accusé GaTmaNnes le 12 septembre

**Le 12 septembre, 1bit accuse GaTmaNnes de vol SANS preuve.**

**Signification :**
- 1bit savait que GaTmaNnes avait un travail original
- 1bit avait reçu la proposition de collaboration
- 1bit a choisi d'accuser au lieu de collaborer

---

## LE VÉRITABLE PROBLÈME

### GaTmaNnes a fait confiance à 1bit

```
GaTmaNnes partage son travail → GaTmaNnes propose une collaboration 
→ 1bit ignore → 1bit accuse GaTmaNnes de vol
```

### 1bit a trahi cette confiance

```
1bit reçoit le travail de GaTmaNnes → 1bit ignore la collaboration 
→ 1bit accuse GaTmaNnes de vol → 1bit abandonne ("I don't have any proof")
```

### GaTmaNnes est innocent

```
GaTmaNnes a partagé son travail PROUVE qu'il n'a rien volé.
GaTmaNnes a proposé une collaboration PROUVE qu'il voulait travailler ensemble.
1bit a ignoré la collaboration PROUVE qu'il ne voulait pas collaborer.
1bit a accusé SANS preuve PROUVE que l'accusation était infondée.
```

---

## CE QU'IL FAUT DIRE

### Argument 1 : GaTmaNnes a partagé son travail

```
"Je t'ai partagé mon travail le 9 septembre.
Je t'ai montré que j'avais un travail avancé.
Je t'ai proposé une collaboration le 11 septembre.
Tu as ignoré ma proposition.
Tu m'as accusé de vol le 12 septembre.
Comment peux-tu accuser quelqu'un de voler ce qu'il t'a partagé ?"
```

### Argument 2 : 1bit a trahi la confiance

```
"Je t'ai fait confiance en te partageant mon travail.
Je t'ai proposé de collaborer.
Tu as ignoré ma proposition.
Tu m'as accusé de vol.
C'est une trahison de confiance."
```

### Argument 3 : GaTmaNnes est innocent

```
"J'ai partagé mon travail avec toi.
J'ai proposé une collaboration.
Tu as ignoré ma proposition.
Tu m'as accusé de vol SANS preuve.
Je suis innocent."
```

---

## URLs DE VÉRIFICATION

1. https://discord.com/channels/@me/1547230854298996817 (Conversation MP)
2. https://github.com/GaTmaNnes/xdna2- (Dépôt partagé le 9 septembre)
3. https://github.com/ROCm/FastFlowLM/issues/636 (Partagé le 9 septembre)
4. https://github.com/ROCm/FastFlowLM/issues/710 (Partagé le 9 septembre)

---

## FICHIERS DE PREUVE

| Fichier | Contenu |
|---------|---------|
| `mp_export.json` | Export complet de la conversation MP |
| `preuve_conversation_mp.md` | Ce document |

---

**Document compilé le 17 septembre 2026**
