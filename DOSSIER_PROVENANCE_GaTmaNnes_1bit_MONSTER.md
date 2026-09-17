# Dossier factuel de provenance et de collaboration --- GaTmaNnes / 1bit-MONSTER

**Période principale examinée :** 4--14 septembre 2026\
**Objet :** établir une chronologie factuelle du travail XDNA2 de
GaTmaNnes, de ses interactions avec 1bit-MONSTER, de la collaboration
technique, des accusations ultérieures et des limites de ce que les
archives permettent d'affirmer.

> **Correction de provenance importante**
>
> La formulation « GaTmaNnes connaissait déjà le dépôt de 1bit avant
> certaines investigations » est incorrecte si elle laisse entendre une
> connaissance ancienne du dépôt ou une influence sur le travail XDNA2
> antérieur de GaTmaNnes.
>
> La position à retenir est la suivante : **GaTmaNnes indique qu'il ne
> connaissait pas le dépôt de 1bit-MONSTER avant l'épisode lié à l'issue
> #720.** Il avait déjà son propre historique de travail XDNA2/Windows
> avant cette découverte. Après avoir découvert le travail/publications
> de 1bit dans ce contexte, il a effectivement lu certaines de ses
> documentations, les a utilisées comme contexte de discussion
> technique, a posé des questions et a poursuivi ses propres
> investigations et validations. Cette exposition ultérieure doit être
> reconnue pour les éléments concernés, mais elle ne doit pas être
> rétroactivement présentée comme l'origine de son travail XDNA2
> antérieur.

------------------------------------------------------------------------

## 1. Résumé exécutif

Les archives examinées montrent trois phases distinctes.

### Phase A --- Travail de GaTmaNnes antérieur à la collaboration

GaTmaNnes présente son projet comme un travail Windows/XDNA2 engagé
depuis longtemps avant les échanges de septembre : chaîne LLM/llama.cpp
→ ggml-xdna → runtime → XRT → Windows NPU driver → XDNA2 → AIE kernels →
DMA/mémoire, avec reverse engineering du chemin Windows, observation
XRT/IOCTL, analyse d'artefacts XCLBIN/ELF/AIEBU, construction/test de
kernels et travail sur l'exécution Qwen3.5.

La correction de provenance à appliquer est essentielle : **GaTmaNnes ne
connaissait pas le dépôt de 1bit avant l'épisode de l'issue #720**,
selon sa clarification actuelle. Son travail antérieur ne doit donc pas
être décrit comme ayant été effectué après lecture du dépôt de 1bit.

### Phase B --- Collaboration explicite des 4--8 septembre

Le 4 septembre, GaTmaNnes demande une validation technique indépendante.
Le 5 septembre, 1bit répond positivement, décrit les zones de
recouvrement entre leurs recherches Linux et Windows et formule
explicitement un intérêt pour le reverse Windows/IOCTL de GaTmaNnes « in
return ».

GaTmaNnes transmet ensuite une analyse technique de 35 Ko sur la
corruption INT4 GEMV/FlowKV. 1bit indique l'avoir lue « end to end »,
valide plusieurs conclusions et crée un « XDNA2 INT4 GEMV
Cross-Validation --- Collaboration Record ».

Ce document formalise : - les deux parties ; - le but de
cross-validation ; - les hypothèses techniques ; - les tests décisifs
; - des « Commitments from our side » de 1bit ; - les artefacts (a)--(d)
demandés à GaTmaNnes.

### Phase C --- Accusation puis changement de cadrage

Le 12 septembre, GaTmaNnes demande précisément les informations qu'il
souhaite recevoir en retour : pipeline kernel → Peano/LLVM-AIE → XCLBIN,
DMA/BD, instruction streams, host-side layouts et méthodologie de
comparaison.

La réponse suivante de 1bit est une accusation générale : « stop
stealing my knowledge » et « That repo is all my research not yours ».

Dans les échanges examinés, malgré les demandes répétées de GaTmaNnes,
aucune liste technique précise de code/fichiers/résultats prétendument
copiés n'est fournie.

Le 14 septembre, 1bit donne une explication plus limitée : son agent
aurait décrit le dépôt de GaTmaNnes comme « close to mine but different
» avec des problèmes de licence. Cette formulation est substantiellement
différente de l'accusation selon laquelle l'ensemble du dépôt serait sa
recherche.

------------------------------------------------------------------------

## 2. Provenance correcte du travail de GaTmaNnes

### 2.1 Ce qu'il ne faut pas écrire

Éviter :

> « GaTmaNnes avait lu le dépôt/documentation de 1bit avant ses
> investigations XDNA2 et a ensuite développé son propre angle. »

Cette phrase mélange deux périodes et peut faire croire que le travail
Windows/XDNA2 de GaTmaNnes est né après exposition au dépôt de 1bit.

Éviter également :

> « GaTmaNnes a tout découvert indépendamment sans jamais avoir vu le
> travail de 1bit. »

Cette formulation serait également trop absolue pour les investigations
menées après leur prise de contact.

### 2.2 Formulation correcte

La formulation factuellement prudente est :

> **GaTmaNnes travaillait déjà sur XDNA2/Windows avant de connaître le
> dépôt de 1bit-MONSTER. Il indique ne l'avoir découvert que dans le
> contexte de l'issue #720. À partir de cette exposition, certaines
> documentations de 1bit ont été lues et discutées. Pour les
> investigations postérieures concernées, il faut donc distinguer
> l'apport contextuel de ces documents des expériences, mesures,
> hypothèses et validations propres de GaTmaNnes. Cette exposition
> ultérieure ne permet pas d'attribuer rétroactivement à 1bit le travail
> XDNA2/Windows réalisé auparavant.**

### 2.3 Pourquoi cette distinction est importante

La provenance doit être évaluée élément par élément et date par date :

1.  **travail antérieur à la découverte du dépôt de 1bit** : chercher
    les fichiers locaux, rapports, commits, issues, logs, binaires,
    hashes et résultats datés ;
2.  **éléments vus chez 1bit après la découverte** : les identifier et
    les créditer lorsqu'ils sont effectivement repris ;
3.  **travail postérieur propre** : distinguer les expériences
    indépendantes, mesures Windows, hypothèses nouvelles et validations
    reproductibles ;
4.  **zones de convergence** : ne pas déduire automatiquement une copie
    lorsqu'elles peuvent provenir d'un upstream commun, de contraintes
    matérielles identiques ou d'une investigation parallèle.

------------------------------------------------------------------------

## 3. État technique de GaTmaNnes présenté le 4 septembre

GaTmaNnes décrit un projet qui n'est plus au stade « comment exécuter un
modèle sur un NPU ».

Il indique travailler sur :

-   LLM / llama.cpp ;
-   ggml-xdna ;
-   runtime ;
-   XRT ;
-   Windows NPU driver ;
-   XDNA2 ;
-   kernels AIE ;
-   DMA/mémoire ;
-   graph composition ;
-   correctness des kernels ;
-   layouts Q4_K et repacking ;
-   attention/GDN ;
-   KV/context ;
-   buffer management ;
-   overhead XRT ;
-   synchronisation ;
-   interaction driver Windows ;
-   validation end-to-end.

Il indique également avoir : - reverse-engineeré des parties du chemin
d'exécution Windows ; - étudié XRT et l'activité IOCTL ; - analysé
XCLBIN/ELF/AIEBU ; - construit et testé des kernels AIE ; - travaillé
sur Qwen3.5 au niveau couche ; - obtenu un chemin fused plus rapide mais
numériquement incorrect ; - obtenu un chemin per-op donnant une sortie
utilisable mais plus coûteuse.

Il insiste déjà sur une règle méthodologique centrale : **performance et
correctness doivent être mesurées séparément**.

------------------------------------------------------------------------

## 4. Réponse de 1bit du 5 septembre : proposition d'échange

1bit répond que le sujet est « close to home » et qu'il travaille sur le
même stack côté Linux/XDNA2.

Il énumère plusieurs recouvrements : - AIE-ML / MLIR / IRON ; - kernels
AIE ; - composition Qwen3.5/GateDeltaNet ; - XRT Linux ; - réduction de
l'overhead par `xrt::runlist` ; - llama.cpp/ggml et layouts de tenseurs
; - dequant bit-exact Q4_K/Q5_K/Q6_K/Q8_0.

Le passage de provenance le plus important est :

> « Windows kernel/driver interfaces --- the one I don't have. I've only
> run the Linux shim. Your IOCTL-level reverse-engineering is the part
> I'd want most in return. »

Ce message établit qu'à cet instant : - 1bit présente le Windows
kernel/driver comme la partie qu'il n'a pas ; - il dit n'avoir utilisé
que le Linux shim ; - il manifeste explicitement son intérêt pour le
reverse IOCTL de GaTmaNnes ; - il emploie « in return », ce qui décrit
un échange de connaissances.

Il conclut en proposant une validation indépendante et en disant être
disposé à comparer les notes.

------------------------------------------------------------------------

## 5. Rapport technique de 35 Ko transmis le 5 septembre

GaTmaNnes transmet ensuite :

**FULL CROSS-VALIDATED ANALYSIS --- NaN / FlowKV / QKV16 / INT4 8-column
failure**

Le reproducer documenté comprend : - `repo_0808` ; - commit `18b583a`
; - Llama-3.2-1B Q4_0 ; - QKV16 ; - FlowKV H16_KV4 ; - GEMV_INT4 ; -
GEMV_INT4_V2 ; - SWIGLU_INT4 ; - 624 appels CONT.

### 5.1 Séquence de corruption observée

Le rapport établit : 1. premier FlowKV fini mais numériquement incorrect
; 2. GEMV INT4 attention-output K2048/N2048/8col ; 3. colonnes 0--3
autour de ±1e36 ; 4. au CONT suivant, FlowKV devient uniformément
`0x7F81` ; 5. cet état persiste ; 6. les NaN Q/QKV16 apparaissent plus
tard dans la cascade.

Le rapport retire donc l'ancien modèle « FlowKV est la première panne ».

### 5.2 Hypothèses éliminées ou fortement réduites

Le rapport documente notamment : - K/V sans NaN dans le poison scan ; -
BO stables ; - commandes dispatchées et `COMPLETED` ; - contrôle BF16
propre ; - v1 et v2 reproduisant le même problème.

Il maintient explicitement la règle :

> `XRT COMPLETED != numerical correctness`

### 5.3 Hypothèse H1

L'hypothèse prioritaire devient un désaccord entre : - packing INT4 côté
host ; - géométrie consommée par le kernel compilé.

Pour K2048/N2048/8col : - host `m_input = 8` ; - kernel `tsi = 4`
(valeur à vérifier précisément dans le sélecteur/binaire).

Le rapport calcule le fragment Q4_0 :

`frag = K/2 + (K/32)*2`

Pour K=2048 : - poids packés : 1024 octets ; - échelles : 128 octets ; -
fragment : 1152 octets.

Il souligne que si `m_input` et `tsi` représentent bien la même
dimension logique de groupement, le désaccord est un problème de contrat
ABI/géométrie.

### 5.4 Contrôle K12288

Le rapport compare avec K12288/N4096/8col : - `tsi = 2` ; -
`m_input = 2` ; - chemin apparemment propre.

Cela renforce la piste d'un problème dépendant de la forme, sans
constituer à lui seul une preuve causale.

### 5.5 Tests décisifs proposés

Le rapport propose notamment : - dump bit-exact du packed buffer ; -
dérivation indépendante du layout attendu ; - zero-input GEMV ; -
pattern INT4 déterministe ; - comparaison 4col/8col ; - comparaison
v1/v2 sur le même packed input ; - matrice minimale d'interleaving
FlowKV ; - canaries autour des BO ; - log des offsets par colonne ; -
audit accumulateur ; - audit/disassembly de la géométrie XCLBIN ; -
vérification MD5/timestamp/cache.

------------------------------------------------------------------------

## 6. Réponse de 1bit : lecture et validation explicites

À 22:31 le 5 septembre, 1bit indique :

> « Read the full cross-validation end to end --- agreed »

Il reprend ensuite des éléments spécifiques : - séparation Failure A /
Failure B ; - GEMV INT4 comme première catastrophe ; - FlowKV `0x7F81`
comme dommage persistant downstream ; - Q NaN comme cascade ultérieure
; - v1/v2 ; - K12288 propre vs K2048 problématique ; - `tsi=4` vs
`m_input=8` ; - geometry-contract bug ; - règle « COMPLETED ≠ correct ».

Cette réponse montre qu'il ne s'agit pas simplement d'un document envoyé
sans preuve de lecture : 1bit répond au contenu technique détaillé.

------------------------------------------------------------------------

## 7. Collaboration Record et engagements de 1bit

1bit fournit ensuite un document structuré :

**XDNA2 INT4 GEMV Cross-Validation --- Collaboration Record**

Il identifie : - **gatman45** : Windows-side XDNA2 / Ryzen AI NPU
execution ; - **1bit-MONSTER** : Linux-side XDNA2, IRON/MLIR-AIE stack.

Le document indique que l'objectif est une revue technique indépendante
et une reproduction/cross-validation.

### 7.1 « Commitments from our side »

Le document contient explicitement une section intitulée :

**Commitments from our side**

Elle comprend trois engagements :

1.  **Packed-buffer diff**\
    À partir du packed buffer + scale stream K2048/N2048/8col, dériver
    le layout attendu contre la référence ggml dequant et effectuer un
    diff byte-by-byte.

2.  **Synthetic GEMV**\
    Exécuter zero-input + deterministic-pattern pour cette géométrie sur
    le harness de 1bit et indiquer si son compilateur sélectionne lui
    aussi `tsi=4`.

3.  **Descriptor checklist**\
    Partager la checklist NoC DMA 32B/8-dword, Memory-Module 24B/6-dword
    et sémantique IRON 4D-DMA pour aider aux tests BO-canary/offsets.

### 7.2 Artefacts demandés à GaTmaNnes

Le même document demande : - (a) packed-buffer hexdump avec offsets
d'échelles ; - (b) sortie réelle de `select_gemv_tiles()` ; - (c) MD5 +
timestamp XCLBIN 4col/8col ; - (d) confirmation que v1/v2 consomment un
packed input byte-identical.

Le statut final est « Awaiting artifacts (a)--(d) ».

Il faut donc distinguer : - les engagements de 1bit ; - les artefacts
supplémentaires demandés à GaTmaNnes ; - les dépendances éventuelles
entre les deux.

Le commitment #1 dépend manifestement du packed buffer fourni par
GaTmaNnes. Les commitments #2 et #3 sont formulés comme du travail
réalisable côté 1bit et semblent moins dépendants des artefacts
(a)--(d).

------------------------------------------------------------------------

## 8. 6--8 septembre : poursuite de l'ouverture de GaTmaNnes

Le 6 septembre, GaTmaNnes propose de partager d'autres rapports
XDNA2/AIE et notes expérimentales portant sur : - Windows/XRT/NPU ; -
GEMV/INT4 ; - packing ; - DMA/géométrie ; - reproductibilité.

Il mentionne également l'issue #2105 comme point de cross-validation
potentiel.

Le 8 septembre, il fournit son issue FastFlowLM #636, datée du 23
juillet 2026, comme trace de son travail antérieur.

------------------------------------------------------------------------

## 9. 12 septembre : demande précise de contrepartie

1bit demande :

> « Curious to what exactly do you need? »

GaTmaNnes répond de façon précise. Il explique avoir : - inference XDNA2
Windows end-to-end via XRT → DeviceIoControl → NPU ; - Llama 3.2 1B
correct à environ 5.2 tok/s ; - Qwen3.5-9B Q4_0 à environ 1.8 tok/s avec
projections/SwiGLU NPU et attention CPU ; - un fused path à environ 33.9
tok/s mécaniquement mais incorrect numériquement.

Il demande : - le pipeline source/build AIE kernel → XCLBIN ; -
Peano/LLVM-AIE et #2262 ; - génération/configuration DMA/BD et
instruction streams ; - host-side buffer layout ; - outils/méthodes de
comparaison host layout ↔ DMA read-set ↔ consommation kernel.

Il réitère l'échange :

> « In return, I can share what I've learned from getting the Windows
> XDNA2 path running, including XRT/DeviceIoControl submission, timings
> and the problems I've already isolated. »

------------------------------------------------------------------------

## 10. Accusation du 12 septembre

La réponse suivante de 1bit est :

> « stop stealing my knowledge and claiming it as your own »

puis :

> « That repo is all my research not yours. »

Il affirme également qu'aucun crédit ne lui a été donné et déclare
GaTmaNnes « Person non grata ».

Dans les archives examinées, cette réponse ne contient pas la
contrepartie technique demandée.

------------------------------------------------------------------------

## 11. Réponse de GaTmaNnes à l'accusation

GaTmaNnes demande immédiatement : - quel travail précis ; - quel code
; - quel document ; - quelle expérience ; - quel résultat ; - quelle
découverte ; - quelle date ; - comment ce travail aurait été obtenu ; -
quelle attribution serait manquante.

Il dit être prêt à corriger toute attribution réellement justifiée.

Cette demande de spécification est répétée plusieurs fois les 12 et 14
septembre.

------------------------------------------------------------------------

## 12. Question licence ≠ question provenance

GaTmaNnes reconnaît avoir eu des problèmes de crédits/licence dans le
dépôt et indique les corriger.

Cette question doit être séparée de la revendication :

> « That repo is all my research not yours. »

Un problème de licence ou d'attribution ne démontre pas automatiquement
que : - le dépôt est une copie ; - la recherche technique entière vient
de 1bit ; - les expériences Windows de GaTmaNnes sont dérivées de 1bit.

Inversement, un travail indépendant n'exonère pas d'une attribution
nécessaire lorsqu'un élément précis provient réellement d'une source
externe.

------------------------------------------------------------------------

## 13. 14 septembre : explication ultérieure de 1bit

Après plusieurs demandes de preuve, 1bit indique que les « alarm bells »
venaient d'utilisateurs Discord.

Il explique avoir demandé à son agent ce qui se passait. Selon sa propre
formulation, l'agent aurait décrit le dépôt comme :

> « brand new repo cleanly made that is close to mine but different but
> there some license problems »

Cette description est importante parce qu'elle est beaucoup plus limitée
que :

> « That repo is all my research not yours. »

Le transcript ne montre toujours pas, à cet endroit, une liste de
fichiers/commits/résultats techniques précis établissant la
revendication générale initiale.

------------------------------------------------------------------------

## 14. Déclaration ultérieure sur Windows

Le 14 septembre, 1bit déclare :

> « I already solved the windows side of things just didn't build the
> executable. That's why I hve 2 npu engined »

Cette phrase doit être confrontée à sa déclaration du 5 septembre :

> « Windows kernel/driver interfaces --- the one I don't have. I've only
> run the Linux shim. »

Ces deux phrases ne prouvent pas à elles seules une dérivation du
travail de GaTmaNnes.

Elles créent cependant une question chronologique vérifiable :

-   quel travail Windows de 1bit existait avant le 5 septembre ?
-   quels commits/artefacts démontrent cette existence ?
-   quels éléments apparaissent entre le 5 et le 14 septembre ?
-   existe-t-il du travail privé antérieur vérifiable ?
-   quelles structures/constants/méthodes sont communes, et quelle est
    leur provenance ?

L'absence d'artefact public antérieur ne prouverait pas que le travail
privé n'existait pas. Mais une affirmation d'antériorité doit être
distinguée d'un artefact daté qui la démontre.

------------------------------------------------------------------------

## 15. Ce que GaTmaNnes reconnaît réellement à propos des documents de 1bit

Le 14 septembre, GaTmaNnes explique avoir lu une documentation de 1bit
sur Strix Halo/OGC, l'avoir remercié et avoir posé une question
technique. Il explique également avoir introduit dans sa réponse son
propre modèle diagnostique :

`logical tensor → packing → expected bytes → BD → DMA geometry → tile consumption → read-set → possible +256-tile anomaly`

Puis il dit avoir poursuivi l'investigation avec ses propres tests,
mesures et observations.

### Correction de contexte indispensable

Ce passage **ne doit pas être interprété comme la preuve que GaTmaNnes
connaissait le dépôt de 1bit avant son travail XDNA2 antérieur**.

Selon la clarification actuelle de GaTmaNnes :

> **il ne connaissait pas le dépôt de 1bit avant l'issue #720.**

La lecture de documentation de 1bit appartient donc à une période
ultérieure. Pour la provenance, il faut dater précisément : - l'issue
#720 et la première exposition ; - les documents de 1bit lus après cette
exposition ; - les travaux de GaTmaNnes antérieurs ; - les travaux
postérieurs potentiellement influencés par le contexte partagé.

------------------------------------------------------------------------

## 16. Formulation de provenance recommandée

### Version courte

> **Le travail XDNA2/Windows de GaTmaNnes précède sa découverte du dépôt
> de 1bit-MONSTER. GaTmaNnes indique n'avoir découvert ce dépôt que dans
> le contexte de l'issue #720. Il a ensuite lu certaines documentations
> de 1bit et les a intégrées au contexte de discussions techniques, tout
> en poursuivant ses propres expériences, mesures et validations. Les
> éléments postérieurs doivent donc être attribués au cas par cas ;
> cette exposition ultérieure ne permet pas d'attribuer à 1bit le
> travail Windows/XDNA2 antérieur de GaTmaNnes.**

### Version stricte pour dossier de preuve

> **Aucune revendication d'indépendance absolue n'est nécessaire. La
> question pertinente est chronologique et matérielle. Pour chaque
> élément contesté, il faut établir (1) sa date d'apparition dans les
> artefacts de GaTmaNnes, (2) la date à laquelle GaTmaNnes a pu accéder
> à l'élément correspondant chez 1bit, (3) les sources upstream communes
> éventuelles, et (4) les différences d'implémentation et de validation.
> GaTmaNnes précise que son premier contact avec le dépôt de 1bit est
> postérieur à son travail XDNA2/Windows déjà engagé et se situe dans le
> contexte de l'issue #720.**

------------------------------------------------------------------------

## 17. Contrepartie de collaboration : état actuel

### Établi

-   1bit propose un échange.
-   Il indique vouloir le reverse Windows/IOCTL de GaTmaNnes « in return
    ».
-   GaTmaNnes transmet une analyse substantielle.
-   1bit confirme l'avoir lue.
-   1bit formalise trois « Commitments from our side ».
-   GaTmaNnes redemande le 12 septembre une contrepartie technique
    précise.

### Non retrouvé dans les archives examinées

Aucune livraison identifiable de : - packed-buffer diff réalisé par 1bit
; - résultat synthetic GEMV de son harness ; - résultat de sélection
`tsi` correspondant ; - descriptor checklist promise ; - pipeline
Peano/LLVM-AIE → XCLBIN demandé le 12 ; - détails DMA/BD/instruction
streams demandés le 12 ; - host-side layout demandé le 12.

### Limite

Le packed-buffer diff dépendait d'un artefact fourni par GaTmaNnes. Il
faut donc établir si les artefacts (a)--(d) ont effectivement été
transmis avant de conclure à la non-exécution du commitment #1.

------------------------------------------------------------------------

## 18. Évaluation factuelle des principales propositions

  -----------------------------------------------------------------------
  Proposition                         État
  ----------------------------------- -----------------------------------
  GaTmaNnes travaillait sur           Documenté par son historique et à
  XDNA2/Windows avant septembre       consolider par artefacts datés

  GaTmaNnes connaissait déjà le dépôt **Contesté/corrigé : GaTmaNnes
  de 1bit avant son travail XDNA2     indique que non ; découverte
                                      seulement autour de l'issue #720**

  GaTmaNnes a ensuite lu certaines    Reconnu par GaTmaNnes
  documentations de 1bit              

  Cette lecture signifie que tout son Non établi
  travail dérive de 1bit              

  1bit reconnaît le travail Windows   Documenté
  de GaTmaNnes lors de la             
  collaboration                       

  1bit dit le 5/09 ne pas avoir le    Documenté dans l'échange
  Windows kernel/driver               

  1bit souhaite le reverse IOCTL « in Documenté
  return »                            

  GaTmaNnes transmet le rapport de 35 Documenté
  Ko                                  

  1bit le lit et répond techniquement Documenté

  1bit formalise des engagements      Documenté

  Ces engagements sont tous livrés    Non retrouvé dans les archives
                                      examinées

  1bit affirme que le repo est « all  Documenté
  my research »                       

  1bit fournit ensuite une preuve     Non retrouvée dans le transcript
  technique détaillée de cette        examiné
  affirmation générale                

  Son agent décrit plus tard le repo  Documenté
  comme « close to mine but different 
  » avec problèmes de licence         

  Il existait des problèmes de        GaTmaNnes en reconnaît et dit les
  licence/crédit                      corriger

  Un problème de licence prouve une   Non
  copie de toute la recherche         

  1bit affirme le 14/09 avoir résolu  Documenté
  Windows                             

  Il avait déjà cette solution        À établir par artefacts datés
  Windows avant le 05/09              

  Il a obtenu sa solution Windows     Non prouvé
  grâce à GaTmaNnes                   
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 19. Standard de preuve à appliquer

Pour éviter toute conclusion excessive, chaque revendication technique
doit être classée :

### PROUVÉ

Artefact exact, daté et reproductible : - commit ; - hash ; - fichier
; - issue ; - log ; - binaire ; - capture horodatée ; - message
original.

### CORROBORÉ

Plusieurs sources indépendantes convergent.

### PLAUSIBLE

Chronologie et similarités compatibles, mais dérivation non démontrée.

### NON PROUVÉ

Affirmation possible mais sans chaîne de preuve suffisante.

### CONTREDIT

Un artefact fiable démontre directement l'inverse.

------------------------------------------------------------------------

## 20. Travail restant pour une analyse de provenance complète

La prochaine étape décisive est une comparaison Git chronologique.

Pour 1bit-MONSTER, rechercher avant et après le 5 septembre : - Windows
XRT ; - D3DKMT ; - DeviceIoControl ; - IOCTL/control codes ; -
`ipustack.sys` ; - engines Windows ; - BO allocation/mapping ; - DMA/BD
; - descriptor layouts ; - XCLBIN/AIEBU ; - host buffer layouts ; -
constants inhabituelles ; - structures et offsets ; - comportements
d'erreur ; - commentaires/documentation indiquant la provenance.

Pour GaTmaNnes : - fichiers locaux antérieurs ; - commits ; - issues
publiques ; - logs ; - timestamps ; - rapports ; - hashes ; - captures
; - binaires ; - premiers résultats Windows fonctionnels.

Il faut particulièrement établir la date exacte de **première découverte
du dépôt 1bit autour de l'issue #720**, car elle sert de frontière de
provenance pour distinguer : - travail antérieur indépendant ; -
exposition ultérieure ; - recherches postérieures potentiellement
convergentes.

------------------------------------------------------------------------

## 21. Conclusion

Les documents examinés ne soutiennent pas une lecture simpliste où l'un
des deux aurait produit l'intégralité de la recherche de l'autre.

Ils soutiennent beaucoup plus précisément ceci :

1.  **GaTmaNnes avait déjà un projet XDNA2/Windows substantiel avant la
    collaboration de septembre.**
2.  **GaTmaNnes précise qu'il ne connaissait pas le dépôt de 1bit avant
    l'épisode de l'issue #720.**
3.  **Après cette découverte, il a effectivement lu certaines
    documentations de 1bit ; ces influences contextuelles doivent être
    reconnues pour les travaux concernés.**
4.  **Le 5 septembre, 1bit présente explicitement le Windows
    kernel/driver comme la partie qu'il n'a pas et demande le reverse
    IOCTL de GaTmaNnes « in return ».**
5.  **GaTmaNnes fournit ensuite un rapport technique substantiel que
    1bit confirme avoir lu intégralement.**
6.  **1bit formalise lui-même la collaboration et ses propres
    engagements techniques.**
7.  **Dans les archives examinées, la livraison correspondante de ces
    engagements n'a pas été retrouvée.**
8.  **Le 12 septembre, l'accusation générale « That repo is all my
    research not yours » n'est pas accompagnée, dans le transcript
    examiné, d'une liste technique précise démontrant cette
    affirmation.**
9.  **Le 14 septembre, l'explication devient plus limitée : repo « close
    to mine but different » et problèmes de licence.**
10. **La question de savoir qui a découvert ou implémenté en premier des
    éléments Windows précis doit être tranchée par les artefacts Git et
    locaux datés, pas par les affirmations Discord seules.**

La position de provenance la plus robuste n'est donc ni « indépendance
absolue » ni « dérivation totale ». Elle est **chronologique et élément
par élément** : travail Windows/XDNA2 de GaTmaNnes déjà existant avant
sa découverte du dépôt de 1bit ; exposition ultérieure reconnue aux
documents de 1bit ; attribution des influences réellement identifiables
; et conservation de la provenance propre des expériences, mesures,
artefacts et résultats antérieurs de GaTmaNnes.
