---
name: end-session
description: Ferme la session en cours d'un projet psy-kit, sans autre question que les features à garder : bilan des changements depuis le départ, entrée de JOURNAL.md close, STATE.md mis à jour, savoir appris rangé au bon endroit, commit et push. À utiliser quand l'auteur dit « on s'arrête », « on ferme », « c'est bon pour aujourd'hui », « fin de session », « on clôt », ou tape /psy-kit:end-session.
---

# End session

Ferme la session de bout en bout, sans aucune question. Lancer ce skill vaut accord pour tout ce
qu'il fait : écrire le journal, STATE.md, les docs et la mémoire, commiter et pousser. L'auteur n'a
plus rien à faire ensuite. Ne s'arrêter que sur un blocage réel (voir « Stop only if »).

La clôture tourne quand la conversation est à son plus long : chaque appel d'outil coûte cher.
Viser une dizaine d'appels. Ne jamais lire en entier `JOURNAL.md`, ni un `STATE.md` long : ils
peuvent peser des centaines de Ko. Ce que la session a fait est déjà dans la conversation.

## Steps

### 1. Load the session
Lire `.session.json` (sujet, départ, baseline). S'il manque, aucune session n'a été enregistrée :
partir de l'entrée du jour de `JOURNAL.md` et de `git status`, sans le signaler.

Pour lire l'entrée du jour : trouver sa ligne de titre (`grep -n "^## <date>" JOURNAL.md`), puis lire
à partir de cette ligne seulement.

### 2. What changed
- `git diff --stat <baseline>` : tout ce qui a changé depuis le départ, commité ou non.
- `git status --short` : les fichiers nouveaux.
- `git log --oneline <baseline>..HEAD` : les commits d'étape de la session.

Trier les changements non commités : ceux de cette session (fichiers modifiés dans cette
conversation) et ceux d'une autre session ouverte en parallèle. Ces derniers ne sont ni écrits, ni
commités, ni annulés.

### 3. Against the plan
Pour chaque étape annoncée à l'ouverture : faite, partielle ou pas faite, avec sa preuve (commit,
fichier, commande lancée et son résultat). Ce qui n'est pas prouvé est noté « partielle » ou « pas
faite » dans le journal et repris dans les Next steps, sans poser de question.

Si le projet a des tests et que du code a changé, lancer une fois le palier complet (la commande de
clôture donnée par son CLAUDE.md, sinon tous les tests) ; le résultat va dans le journal. Un échec ne bloque pas la clôture : il devient la première Next step.
Ne pas le relancer si le palier complet est déjà passé dans cette session après le dernier changement
de code : reprendre ce résultat. Ne garder de la sortie que le bilan et les échecs (`tail`, filtre),
jamais le log entier.

### 4. Write everything
- **Journal** : clore l'entrée du jour : ce qui a été fait, les décisions et leur raison, les mesures,
  ce qui a échoué et ce qu'on en retient. Si l'entrée est la dernière du fichier, ajouter la suite à la
  fin (`cat >> JOURNAL.md <<'EOF'`) sans relire le fichier ; sinon, modifier l'entrée là où elle est,
  après n'avoir lu qu'elle.
- **STATE.md** : le tenir à jour sur place, jamais compléter par le bas. Ne toucher qu'au paragraphe de
  tête (où en est le projet) et aux sujets travaillés ou évoqués pendant la session ; les autres
  sujets ne bougent pas. Lire seulement ces passages (`grep -n "^## " STATE.md`, puis lecture par
  plage) et les modifier un par un. Chaque sujet touché dit où il en est, ses « Next steps » (la
  première permet de reprendre proprement) et ses « Open questions ». Retirer ce qui est fait. Un sujet
  évoqué mais pas traité va dans le sujet qui le concerne plutôt que dans un nouveau. Ne réécrire le
  fichier entier que s'il fait moins de 15 000 caractères.
  Au-delà de 40 000 caractères, ne pas le ranger pendant la clôture (trop cher) : le signaler dans le
  message final et proposer une session de rangement.
- **Knowledge** : seulement s'il y a quelque chose de durable. Sinon, sauter ce point sans rien lire.
  Pour trouver un doc existant, chercher par mot-clé (`grep -ril`) au lieu de lire les docs. Écrire
  chaque chose durable apprise à sa destination :

| Ce qu'on a appris | Destination |
|---|---|
| Comment marche une partie du projet, un piège | `docs/<topic>.md` (un doc existant d'abord) |
| Un choix, avec les options écartées | `docs/decisions/NNNN-<slug>.md` (modèle `${CLAUDE_PLUGIN_ROOT}/templates/decision.md`) |
| Une contrainte permanente pour ce projet | `.claude/rules/<name>.md`, au format Trigger / Action / Check / Anti-pattern |
| Une commande non devinable, la carte du projet | `CLAUDE.md` |
| Une préférence de l'auteur valable pour tous ses projets | sa mémoire utilisateur |

Passer aussi en revue les corrections que l'auteur a faites pendant la session sur la façon de
travailler : celles qui doivent changer les sessions suivantes sont écrites de la même façon. Dans le
doute sur la portée d'une correction, la ranger dans le projet plutôt que dans la mémoire.

- **Features** : si le CLAUDE.md du projet déclare un registre de features, ne rien y ajouter d'office :
  lister en numéros les changements visibles de la session (d'après le diff et le journal) et demander
  à l'auteur lesquels méritent une entrée. N'écrire que celles qu'il choisit (date de la session,
  commit d'étape quand il existe). C'est la seule question de la clôture.
- **Notion** (profil Notion) : rendre les tâches prises par cette session (règle « Claim the task
  first ») : Done si commitées et testées, sinon In progress ; Session vidée dans les deux cas.

### 5. Commit and push
- Identité git : si le hook a signalé un écart, poser `user.email` local à la valeur de
  `~/.claude/psy-kit/config.json`, puis continuer.
- Commiter les fichiers de cette session seulement (journal, STATE.md, docs, mémoire du projet, code
  pas encore commité), en les nommant un par un : jamais `git add -A`. Un fichier partagé avec une
  autre session (JOURNAL.md, STATE.md, code commun) n'entre qu'avec ses propres lignes. Un commit,
  message en anglais qui décrit la session.
- S'il existe un dépôt distant suivi, pousser la branche. S'il est en avance, `git pull --rebase`
  puis pousser. Jamais de `--force`.

### 6. Close
Supprimer `.session.json`. Puis un seul message court à l'auteur : ce qui a été fait, la première Next
step, le commit poussé, et ce qui a été laissé de côté (fichiers d'une autre session, test en échec).

## Stop only if
- un conflit de rebase ne se résout pas sans choisir entre deux versions du travail de l'auteur ;
- le push est refusé (droits, dépôt protégé) ;
- un fichier qui ressemble à un secret (`.env`, clés, jetons) ferait partie du commit : le laisser
  hors du commit et le dire.

Dans ces cas, tout le reste est quand même écrit et commité ; seul le point bloquant est signalé.
