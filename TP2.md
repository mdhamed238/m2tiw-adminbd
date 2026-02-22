# M2TIW - Admin BD
## TP2 : Restauration de données


### Objectifs
Le but de ce TP est d’arriver à restaurer un cluster `PostgreSQL` en utilisant différentes sauvegardes. L’outil de sauvegarde préconisé est `pgBackRest`. Même si cet outil ne fait pas partie du projet PostgreSQL, c’est un des meilleurs outils de sauvegarde physique utilisable aujourd’hui.

Vous êtes libre d’utiliser un autre outil si vous le souhaitez, mais il devra forcément vous permettre de faire du `Point In Time Recovery` (PITR).

### Travail demandé
Vous devrez fournir en fin de TP un "runbook" de vos manipulations, comme pour le TP1.

Au fil de votre runbook, vous donnerez les réponses aux questions suivantes:

 - Qu’est-ce qu’une sauvegarde full ?
 - Qu’est-ce qu’une sauvegarde incrémentale ?
 - Quelle est la différence entre une sauvegarde incrémentale et une sauvegarde différentielle ?
 - Que signifie PITR ?
 - Quelle est la différence entre une sauvegarde physique et une sauvegarde logique ?
 - Que signifie WAL ?
 - Pourquoi a-t-on besoin des WALs lors d’une sauvegarde physique ?

### Générer des données
Restaurer une base de données vide n’a que peu d’intérêt. Nous allons utiliser l’outil `pgbench` fourni avec `PostgreSQL` pour générer des données dans une base `benchdb` que vous aurez créée auparavant.

L’initialisation des tables de l’outil `pgbench` se fera avec un scale factor de 10.

Vous fournirez un comptage des lignes des tables `pgbench_tellers` et `pgbench_accounts`.

### Restauration
L’outil officiel pour effectuer des sauvegardes d’un cluster Postgres est `pg_basebackup`, malheureusement, cet outil est limité par son design puisqu’il a été pensé pour la sauvegarde et non pour la restauration des données.

Il est donc préférable d’utiliser `pg_backrest` qui est beaucoup plus convivial.

Suivez ensuite les étapes suivantes :

 - Effectuez une sauvegarde full.
 - Supprimez la totalité des lignes de la table pgbench_tellers.
 - Effectuez une sauvegarde incrémentale.
 - Supprimez les lignes de pgbench_accounts pour lesquelles la colonne bid vaut 2.
 - Vérifiez le nombre de lignes dans la table pgbench_accounts.
 - Restaurez la base dans l’état dans lequel elle était avant l’étape 4.
 - Vérifiez le nombre de lignes dans la table pgbench_accounts.
 - Restaurez la base dans l’état dans lequel elle était avant l’étape 2.
 - Vérifiez le nombre de lignes dans les tables pgbench_tellers et pgbench_accounts.
 - Retrouver une erreur dans des WALs
 - La plupart du temps, nous n’avons qu’une idée approximative de l’heure où une requête destructrice a été envoyée en production. Nous allons “ouvrir” les WALs pour voir ce qu’il y a dedans.

Pour corser un peu les choses, assurez vous de simuler des transactions en utilisant `pgbench ainsi:

> while :; do pgbench -c 4 -j 1 -T 60 benchdb; sleep 1; done

Ensuite, faites “la boulette” en supprimant les lignes de `pgbench_accounts` pour lesquelles la colonne bid vaut 2.

Avant d’aller regarder les WALs, vous aurez besoin de pouvoir identifier la table avec son oid ainsi que le tablespace et la base de données. Voici la requête permettant de récupérer ces données:

> select
>  coalesce(tbs.oid, db.dattablespace) as tablespace,
>  db.oid as database,
>  t.relfilenode as table
> from pg_class t left outer 
>  join pg_tablespace tbs on t.reltablespace=tbs.oid
>  cross join pg_database db
> where t.relname='pgbench_accounts'
>  and db.datname=current_database();

L’outil à utiliser pour regarder dans les WALs est `pg_waldump` (voir la [documentation](https://www.postgresql.org/docs/current/pgwaldump.html)).

Il ne reste plus qu’à comprendre la sortie de `pg_waldump` pour pouvoir isoler la requête qui a détruit des données pour trouver le point dans le temps auquel vous pouvez restaurer vos données en en perdant le moins possible.

### Vous êtes perdu ?
Si vous ne savez pas par quoi commencer, voici des questions pour vous aiguiller:

 - Quelle est la manière corecte d’installer un nouvel outil en production ?
 - Comment peut-on rechercher un package avec Ubuntu ?
 - Pour faire une sauvegarde, recherchez la documentation de votre outil de sauvegarde.
 - Pour faire une restauration, la documentation devrait également vous aider.
 - Si vous ne comprenez toujours pas, demandez-vous quel backup set est pris par défaut par `pgBackRest`.
 - Si vous ne savez pas où trouver vos fichiers Wals archivés, c’est peut-être que vous avez raté une étape de configuration de votre sauvegarde.