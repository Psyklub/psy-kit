# 0004 — end-session tourne seul, jusqu'au push

- Date: 2026-11-28
- Status: accepted

## Context

La clôture demandait un oui avant d'écrire, puis une seconde question avant de pousser. L'auteur
veut lancer `end-session` et n'avoir plus rien à faire.

## Decision

Lancer `end-session` vaut accord pour tout ce qu'il fait : journal, STATE.md, docs, règles, mémoire,
registre de features, commit, puis push vers le dépôt distant suivi. Aucune question. Le skill ne
s'arrête que sur un blocage réel : conflit de rebase qui demande de choisir, push refusé, fichier qui
ressemble à un secret. Il ne commite que les fichiers de sa propre session.

Remplace, pour la clôture seulement, « on ne pousse que sur demande explicite » de 0002 : la demande
explicite, c'est le lancement du skill. En cours de session, la règle de 0002 reste.

## Rejected

- Garder une validation unique avant d'écrire : c'est justement l'étape que l'auteur ne veut plus faire.
- Commiter sans pousser : laisse encore une action à l'auteur.
- `git add -A` : ramasserait le travail d'une autre session ouverte en parallèle.

## Consequences

- Une erreur de rangement se corrige après coup, dans la session suivante, plutôt qu'avant l'écriture.
- Un test en échec ne bloque pas la clôture : il devient la première Next step de STATE.md.
