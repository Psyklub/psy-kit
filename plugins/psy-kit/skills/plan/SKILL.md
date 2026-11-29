---
name: plan
description: Passe de production dans Notion pour un projet psy-kit : vide l'Inbox (les idées vont dans les 📝 Notes des sujets, les demandes claires deviennent des tâches), puis propose les tâches du jour en liste numérotée et passe en « This week » celles que l'auteur choisit. À utiliser quand l'auteur dit « range l'Inbox », « prends ce qu'il y a dans Notion », « range les notes dans les tâches », « propose-moi des tâches pour aujourd'hui », « session prod », ou tape /psy-kit:plan.
---

# Plan

Fait passer ce que l'auteur a jeté dans l'Inbox Notion vers sa bonne place, puis propose le travail du
jour. Méthode Notion du profil (`rules/notion.md`) : une note brute reste au niveau 📝 Notes, rien n'est
validé, écarté ni supprimé sans l'auteur, sauf l'Inbox vidée une fois chaque entrée rangée.

Ne touche pas au dépôt : pas de `.session.json`, pas d'entrée de JOURNAL.md (une autre session peut
tourner dans le dépôt). Si l'auteur enchaîne sur du code, ouvrir alors une session avec `start-session`.

## Steps

### 1. Find the project in Notion
La section `## Notion` du CLAUDE.md donne la page racine ; sinon, chercher la page du projet par son
nom. Lire : la page racine, 📝 Notes (l'Inbox est en haut), et toutes les tâches de la base Tasks qui
ne sont pas « Done » (une requête : id, statut, taille, type, sujet, nom). Lire une tâche récente pour
reprendre le format de son texte. Connecteur Notion absent : le dire en une ligne et s'arrêter.

### 2. Read every entry
Pour chaque entrée de l'Inbox, y compris les images (les ouvrir pour pouvoir les décrire) :
- **Tâche** : un retour, un bug ou une demande assez précise pour être faite (« faire que… »,
  « quand X, il faut Y »). Elle part dans Tasks.
- **Idée** : une proposition de contenu (balle, monstre, boss, quête, mécanique) à concevoir avant de
  coder. Elle part dans les 📝 Notes de son sujet.
- **Doublon** : une tâche ouverte dit déjà la même chose. Ajouter une ligne datée dans cette tâche
  (« Inbox JJ/MM : redit par l'auteur, « … » »), ne rien créer.
- **Hors projet** : la note concerne un autre projet. La laisser dans l'Inbox, marquée en gris
  « (pas <projet> : à ranger côté <autre>) », et le signaler dans le bilan.
- Entrée trop courte pour savoir ce qu'elle demande : la ranger comme idée avec « (sans détail) ».

Plusieurs lignes qui parlent du même sujet (un boss sur trois lignes) forment une seule entrée.

### 3. Write the ideas
Dans la page 📝 Notes du sujet (Sujet / Ideas / Notes), qui porte le bloc synchronisé d'origine :
écrire là, pas dans la copie de la racine. Une ligne par idée, réécrite en français clair, la forme
décrite d'abord, suivie de `<span color="gray">(Inbox JJ/MM)</span>`. Une idée qui complète une liste
existante (monstres, boss) se range dessous, en sous-point. Une image se recopie avec sa source
`notion-file-block://…` telle quelle, juste sous son idée.

### 4. Create the tasks
Dans la base Tasks, statut Backlog : nom en anglais, court, qui dit l'effet voulu ; sujet, taille
(S, M, L), type (Feedback, Feature, Bug, Design, Research). Texte en français :
`Inbox JJ/MM : <la demande>`. Phrase ambiguë : citer les mots exacts de l'auteur entre guillemets
plutôt que deviner. Ajouter ce que le dépôt sait déjà quand c'est utile (interrupteur de feature,
tâche liée par son id). Créer toutes les tâches en un seul appel.

### 5. Empty the Inbox
Retirer de l'Inbox chaque entrée rangée, image comprise ; ne garder que les entrées hors projet.
Vérifier une page modifiée en la relisant seulement quand elle porte une image recopiée.

### 6. Propose today's tasks
Liste numérotée de 6 à 8 tâches, une ligne chacune, en mots simples : `N. KASE-xx : ce qu'on verra
changer`. Choisir d'abord les petites tâches (S) qui se font en série, les nouvelles du jour comprises,
puis ce qui reste en « This week » ; laisser les tâches « In progress » (une autre session les tient)
et celles qui demandent une conception. L'auteur répond par numéros.

### 7. Apply the choice
Passer en « This week » les tâches choisies. Si l'auteur dit de les faire (« go », « fais-les en
série ») : ouvrir une session avec `start-session` et les enchaîner, une tâche après l'autre.

## Report
Cinq lignes au plus avant la liste : combien de tâches créées (ids), où sont allées les idées, les
doublons, ce qui reste dans l'Inbox et pourquoi.
