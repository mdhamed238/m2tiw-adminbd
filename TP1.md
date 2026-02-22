# M2 TIW - Admin BD
## TP1: Installation


### Objectif
Le but de ce TP est d’installer `PostgreSQL` sur vos VM Linux. Vous avez accès à 2 VM. La première va vous permettre d’installer Postgres manuellement pour bien comprendre les étapes à effectuer. La deuxième devrait vous permettre d’installer automatiquement une nouvelle instance de Postgres grâce à `Ansible`.

La version installée sera la dernière version disponible.

### Travail demandé
Vous devez fournir en fin de TP un `runbook` de vos manipulations.

> Dans un système informatique ou un réseau, un `runbook`, retranscrit littéralement dossier 
> "d’exploitation", est une compilation systématique des procédures et des opérations que 
> l’administrateur ou l’opérateur du système effectue.

Quelques liens : 
 - Voir [Wikipedia](https://fr.wikipedia.org/wiki/Runbook)
 - Voir un exemple de runbook: [How to deploy WordPress with highly available PostgreSQL](https://www.enterprisedb.com/postgres-tutorials/how-deploy-wordpress-highly-available-postgresql)

### À propos des sources d'information
Il est important de faire très attention aux sources de vos différentes recherches internet, tant n’importe qui peut dire n’importe quoi sur internet.

Voici quelques sources sécurisées:

 - [Le site officiel de PostgreSQL](https://www.postgresql.org/)
 - [La documentation officielle de PostgreSQL](https://www.postgresql.org/docs/current/index.html)
 - [Le site d’EDB](https://www.enterprisedb.com/)
 - [Le site de Crunchy Data](https://www.crunchydata.com/)


> À noter que EDB and Crunchy Data sont les 2 sociétés qui embauchent le plus de développeurs et experts de PostgreSQL.

Des sources comme "Developpez.com", "Comment ça marche" ou "Digital Ocean" ne peuvent pas être considérées comme des sources sécurisées. Tout particulièrement si les protocoles d'instalation proposés sont :
 - uniquement graphique, donc pas une installation officielle de PostgreSQL
 - avec compilation des sources (chose à ne JAMAIS faire en production)
 - faits à partir des dépôts de la distribution au lieu de prendre les dépôts communautaires


### Installation manuelle
Votre `runbook` devra détailler les différentes étapes (et le pourquoi de chaque étape) de l’installation de PostgreSQL et de la création de l’instance. À la fin de l’installation, vous configurerez Postgres pour qu’il puisse utiliser un maximum d’un quart de la RAM de la VM comme mémoire partagée. Pour des raisons de sécurité, vous veillerez à ce que le chiffrement des mots de passe se fasse en scram-sha-256.

En fin d’installation, vous vous connecterez à l’instance et créerez un utilisateur “myTIWuser” qui sera propriétaire d’une nouvelle base de données “myTIWdb”.

Vous configurerez alors votre instance pour qu’elle accepte les connections depuis la VM d’un autre binôme, sans ouvrir pour autant votre instance à toutes les machines du monde. Ce même binôme aura lui aussi configuré son instance pour accepter une connexion depuis votre VM. Vous vous connecterez alors à la base de données "myTIWdb" de l’autre binôme en utilisant l'utilisateur "myTIWuser" et le mot de passe fourni par l’autre binôme.

### Installation automatique
Dans cette partie, le but est d’automatiser toutes les étapes de l’installation manuelle en fournissant un `runbook` commenté qui fera référence à ces étapes.

De la même manière que pour l’installation manuelle, votre `runbook` devra comporter la configuration de la mémoire partagée, la configuration du mode de chiffrement des mots de passe ainsi que la création d’un utilisateur “myTIWuser” et d’une base de données “myTIWdb”, détenue par “myTIWuser”.

Enfin, votre runbook devra permettre l’accès à la base de données "myTIWdb" avec l’utilisateur "myTIWuser" depuis la VM d’un autre binôme.

Vous testerez ensuite manuellement l’accès à la base de donnees de ce binôme avec le mot de passe fourni.

### Allons encore un peu plus loin
Sur une des bases de données créées, vous créerez une table :
`myTIWtable(myid integer, mydate tmestamp with timezone)`
, avec myid la clé primaire de myTIWtable. Vous insérerez alors dans cette table un ensemble de nouveaux n-uplets ayant comme valeur de mydate chaque minute entre le 24 février et le 6 mars de cette année.

### Vous êtes perdu ?
Si vous ne savez pas par quoi commencer, voici des questions pour vous aiguiller:

 - Quelle est la dernière version de PostgreSQL ?
 - Quel site vous paraît le plus approprié pour trouver la procédure d’installation de PostgreSQL ?
 - Allez sur ce site dites-vous bien qu’il doit y avoir un gros bouton pointant sur la section que vous cherchez…
 - Regardez bien les étapes décrites et copiez-collez les commandes
 - Si vous avez des soucis de connexion à une instance, suivez ce guide: Can’t connect to Postgres.
 - Pour ansible, sur quel site pensez-vous trouver des informations ?
 - Pour un bon démarrage d’ansible du point de vue de Postgres, vous pouvez lire le post suivant : [https://www.enterprisedb.com/blog/ansible-loves-postgresql](https://www.enterprisedb.com/blog/ansible-loves-postgresql)
 - Pour la partie SQL, pensez à utiliser `generated always as identity` [https://www.postgresql.org/docs/current/sql-createtable.html](https://www.postgresql.org/docs/current/sql-createtable.html) et `generate_series` [https://www.postgresql.org/docs/current/functions-srf.html](https://www.postgresql.org/docs/current/functions-srf.html).
