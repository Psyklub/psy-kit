---
name: daily-plan
description: Organise la journée d'un projet psy-kit dans Notion : relit la base Tasks (fait aujourd'hui, en cours, reste d'hier), propose dans l'ordre de travail les tâches du jour en liste numérotée, puis passe celles que l'auteur garde au statut « Today », numérotées. Se relance autant de fois que voulu dans la journée pour réorganiser ce qui reste. À utiliser quand l'auteur dit « organise ma journée », « tâches du jour », « on refait le plan », « réorganise les tâches », « qu'est-ce qui reste aujourd'hui », ou tape /psy-kit:daily-plan.
---

# Daily plan

Tient la liste du jour dans la base Tasks de Notion : statut **Today**, propriété **Order** (rang dans
la journée) et propriété **Day** (date à laquelle la tâche a été mise dans la journée). Chaque passage
part de ce que Notion dit maintenant : ce qui est fini sort de la liste, le reste se réordonne.

Ne touche pas au dépôt : pas de `.session.json`, pas d'entrée de JOURNAL.md (une autre session peut
tourner dans le dépôt). Le JOURNAL.md se lit seulement.

## Steps

### 1. Read the day
La section `## Notion` du CLAUDE.md donne la page racine ; sinon, chercher la page du projet par son
nom. Lire en une requête toutes les tâches qui ne sont pas « Done », plus les tâches « Done » dont
Day est aujourd'hui (id, statut, taille, type, sujet, nom, Day, Order). Lire les entrées du jour de
JOURNAL.md : elles disent ce que les sessions ont fait et ce qui les bloque. Connecteur Notion absent :
le dire en une ligne et s'arrêter.

### 2. Set up the base, once
Si le statut n'a pas l'option « Today », ou s'il manque Day ou Order : les ajouter en un appel
(l'option Today dans le groupe « to do », après This week ; Day en date, Order en nombre ; garder
toutes les options existantes du statut), puis créer dans la base une vue tableau « Today » filtrée
sur Today et triée par Order. Le dire en une ligne.

### 3. Sort what is there
- **Fait aujourd'hui** : « Done » avec Day aujourd'hui.
- **Reste d'un autre jour** : « Today » avec un Day passé.
- **En cours** : Session remplie. Elle reste à la session qui la tient : la citer, ne pas la proposer.
  Une tâche In progress à Session vide est libre et compte parmi les candidates.
- **Candidates** : « Today » du jour, puis « This week », puis le Backlog.

### 4. Propose the day
Liste numérotée, dans l'ordre où les faire, de 6 à 8 tâches pas encore faites, une ligne chacune en
mots simples : `N. KASE-xx : ce qu'on verra changer`. Pour ordonner :
- d'abord ce qui bloque ou casse le jeu (bugs, tests en échec), puis le reste de la liste du jour
  déjà commencée ;
- à la suite, les tâches qui touchent le même sujet ou les mêmes fichiers, pour les faire en série ;
- les petites (S) avant les moyennes ; une grande (L) ou une tâche Design seulement si l'auteur la
  demande ;
- marquer `(nouvelle)` une tâche qui n'était pas dans la liste au passage d'avant.

Au-dessus de la liste, trois lignes au plus : ce qui est fait aujourd'hui (ids), ce qui est en cours
ailleurs, ce qui sort de la liste et pourquoi. L'auteur répond par numéros, dans l'ordre qu'il veut ;
« go » ou « ok » garde la liste telle quelle.

### 5. Apply the choice
- Tâches gardées : statut Today, Day aujourd'hui, Order 1, 2, 3… dans l'ordre de l'auteur.
- Tâches « Today » qu'il ne garde pas : retour en « This week », Day et Order vidés.
- Ne jamais toucher une tâche « Done » ni une tâche en cours dans une autre session.

Mettre à jour toutes les tâches en un minimum d'appels, puis donner le lien de la vue Today.

### 6. Work the list
Si l'auteur dit de les faire (« go », « fais-les en série ») : ouvrir une session avec `start-session`
et prendre les tâches dans l'ordre d'Order. Chaque tâche suit la règle « Tasks follow the work » du
profil Notion : prise d'abord (règle « Claim the task first » : In progress et Session remplie), Done une
fois commitée et testée, Session vidée ; Day ne change pas.

## Running it again
Un nouveau passage dans la journée refait les étapes 1, 3, 4 et 5 : les tâches finies sont sorties
d'elles-mêmes (statut Done), le reste est renuméroté. Le lendemain, les tâches restées en Today
apparaissent comme « reste d'un autre jour » et sont proposées en tête.
