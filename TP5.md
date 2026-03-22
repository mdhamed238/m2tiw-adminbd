# M2TIW - Admin BD
## TP5 : Optimisation


### Objectifs
L’objectif de ce TP est d’éfleurer ce qu’est l’optimisation. L’optimisation de requêtes SQL est un constant équilibre à trouver entre l’amélioration des performances d’une requête particulière sans dégrader les performances de toutes les autres requêtes.

Les données que vous allez utiliser sont des données d'astronomie disponibles dans l'archives [data.tar.gz](./ressources/data.tar.gz).
Les deux scripts objets.sql et sources.sql vous permettre  de créer respectivement les tables permeettant de stocker les objets et les sources. Les différents fichiers .gz sont des fichiers de données compressés.


### Travail demandé
Il vous est demandé durant ce TP d’écrire un rapport comportant les commandes que vous avez lancées.

Tout au long de ce rapport vous répondrez aux questions suivantes:

 1. Pourquoi faut-il toujours lancer une commance vacuum analyze après un import de données ?
 2. Comment peut-on analyser les plans d’exécutions avec PostgreSQL ?
 3. Que signifient les différentes données fournies dans le plan d’exécution ?
 4. Que pouvez-vous dire sur l’impact des index sur les requêtes d’écriture ? Comment l’expliquez-vous ?

### Import de données
La base de données comporte deux tables, objects et sources. Il vous est demandé d’importer toutes les données fournies, même si cette opération est lente.

Vous pouvez utiliser une boucle bash pour importer les données.

Importez toutes les données pour pouvoir faire le TP correctement.

### Analyse de requête en lecture
Vous commencerez par écrire les trois requêtes suivantes:

 - Pour chaque objet de la table objects, afficher le nombre de sources de la relation sources qui correspond à cet objet.
 - Afficher les paires de sources qui ont la même valeur de RA arrondi à 0.1 près.
 - Donner les objets qui ne sont pas associés à une source.
 - Vous analyserez et améliorerez les temps de réponse dei ces trois requêtes.

### Analyse de requête en écriture
Pour comprendre l’impact de tous les index créés précédement sur une requête d’écriture, nous comparerons les performances de la requête suivante, avec et sans index.

La requête SQL devra mettre à jour l’attribut ra de la table source avec la valeur 2*ra².

### Vous êtes perdu ?
Si vous ne savez pas par quoi commencer, voici des questions et notes pour vous aiguiller:

Rappelez-vous que la meilleure manière d’optimiser une requête SQL, c’est de supprimer tout ce qui est inutile.
[use-the-index-luke.com](https://use-the-index-luke.com/) peut vous aider.