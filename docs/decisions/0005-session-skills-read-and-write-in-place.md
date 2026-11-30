# 0005 — Les skills de session lisent et écrivent par morceaux

- Date: 2026-11-30
- Status: accepted

## Context

Dans un projet suivi longtemps, `STATE.md` et `JOURNAL.md` grossissent : 182 Ko et 533 Ko dans un
projet de jeu au bout de quelques semaines [source: mesure du 2026-11-30]. `end-session` réécrivait
`STATE.md` en entier et pouvait relire `JOURNAL.md` en entier. Comme la clôture tourne quand la
conversation est la plus longue, chaque appel d'outil y coûte cher, et une réécriture complète coûte
autant de texte produit que le fichier pèse.

## Decision

- `STATE.md` est mis à jour sur place : le paragraphe de tête et les sujets touchés pendant la session,
  rien d'autre. Réécriture complète seulement sous 15 000 caractères. Au-delà de 40 000, la clôture ne
  range pas le fichier : elle le signale et propose une session de rangement.
- `JOURNAL.md` ne se lit jamais en entier : on cherche le titre de l'entrée et on lit à partir de lui.
  La clôture ajoute à la fin du fichier sans le relire quand l'entrée du jour est la dernière.
- Le palier complet de tests n'est pas relancé s'il est déjà passé après le dernier changement de code ;
  seuls le bilan et les échecs entrent dans la conversation.
- Les marques de coupe du hook disent de lire par section, plus « lire le fichier pour la suite ».

## Rejected

- Garder la réécriture complète : un coût qui grandit avec le projet à chaque clôture.
- Archiver le journal dans un autre fichier : inutile tant qu'il n'est jamais lu en entier.

## Consequences

- Un sujet que la session n'a pas touché peut rester périmé dans `STATE.md` ; il est corrigé quand on
  y revient, ou lors d'une session de rangement.
