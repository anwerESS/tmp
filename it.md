Oui. Cette réunion avec CA-GIP et éventuellement le DBA est une bonne occasion de présenter ton inventaire PostgreSQL et de clarifier les prochaines étapes de la migration.

Comme tu as déjà préparé la liste de courses, tu peux poser des questions concrètes. Je te propose des formulations simples et naturelles, faciles à utiliser à l'oral.

### 1\. Livraison de l'infrastructure SQL Server

Ces questions sont plutôt destinées à CA-GIP.

* Est-ce qu'on a une visibilité sur la date de livraison des nouvelles bases ?

* Est-ce que tous les environnements seront livrés en même temps ou on va commencer par DEV ?

* Quelle version de SQL Server est prévue ?

* Est-ce qu'on aura directement accès aux nouvelles bases ou il faudra faire des demandes d'accès ?

* Est-ce que les demandes d'ouverture de flux ont déjà été faites ?

### 2\. Stratégie de migration

Ces questions sont plutôt destinées au DBA.

* Est-ce qu'on a déjà une idée de la stratégie de migration qu'on va mettre en place ?

* Est-ce qu'il y a un outil de migration recommandé par CA-GIP ?

* Est-ce que la création des schémas et des tables sera prise en charge par le DBA ou par l'équipe applicative ?

* De notre côté, est-ce qu'on doit fournir les scripts DDL déjà convertis en SQL Server ?

* Est-ce qu'on prévoit de faire une première migration de test sur DEV ?

### 3\. Conversion des scripts SQL

C'est un point important pour savoir sur quoi tu peux avancer dès maintenant.

* Est-ce qu'on peut déjà commencer à convertir les scripts PostgreSQL ou il vaut mieux attendre la livraison des nouvelles bases ?

* Est-ce qu'il y a des standards ou des recommandations à respecter pour la conversion des scripts ?

* Est-ce que le DBA va aussi nous accompagner sur la conversion ou uniquement sur la migration des données ?

### 4\. Liste de courses et inventaire

Tu peux profiter de la réunion pour présenter ton travail.

> De mon côté, j'ai déjà fait l'inventaire de la base PostgreSQL DEV et, à partir de ça, j'ai préparé une première version de la liste de courses pour le DBA.

Ensuite, tu peux poser ces questions :

* Est-ce que vous avez un format spécifique pour la liste de courses ?

* Pour l'instant, je me suis basé sur DEV. Est-ce qu'il faut également préparer un inventaire pour chaque environnement ?

* Est-ce que vous avez besoin du détail des colonnes, des contraintes et des index, ou principalement de la liste des schémas et des tables ?

* Est-ce qu'il y a d'autres informations dont vous avez besoin pour préparer la migration ?

### 5\. Questions techniques spécifiques à SQUID AI

D'après ton premier inventaire, certains points méritent d'être abordés assez tôt.

| Sujet                    | Question à poser oralement                                                                                     |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| Collation                | Est-ce qu'on connaît déjà la collation qui sera utilisée sur SQL Server ?                                      |
| Stockage vectoriel       | Est-ce que la version de SQL Server prévue supporte le stockage et la recherche vectorielle dont on a besoin ? |
| Full-text search         | Est-ce que la recherche full-text sera disponible sur les nouvelles bases ?                                    |
| Organisation des schémas | Est-ce qu'on peut garder la même organisation des schémas que sur PostgreSQL ?                                 |
| Sécurité                 | Est-ce qu'il y a des contraintes particulières liées à la classification C4 des données ?                      |
| Authentification         | Quel mode d'authentification est prévu pour les connexions applicatives ?                                      |
| Permissions              | Quels seront les droits dont on disposera sur les environnements hors production ?                             |
| Performances             | Est-ce qu'il y a des recommandations particulières concernant les tests de performance après la migration ?    |

### 6\. Répartition des responsabilités

Il est également important de comprendre qui va prendre en charge chaque partie du chantier.

CA-GIP

Infrastructure

Livraison des bases

Accès et réseau

Configuration cible

DBA

Bases de données

Stratégie de migration

Transfert des données

Contrôles d'intégrité

Ton équipe

Partie applicative

Inventaire

Analyse d'impact

Adaptation du code

Tests fonctionnels

Répartition indicative des responsabilités, à confirmer pendant la réunion.

Tu peux simplement demander :

> Juste pour clarifier la répartition des tâches, qu'est-ce qui sera pris en charge par le DBA et qu'est-ce qu'on doit préparer de notre côté ?

### 7\. Les 7 questions que je te conseille de garder pour cet après-midi

Tu n'as pas besoin de poser toutes les questions précédentes. Certaines seront probablement abordées naturellement pendant la réunion.

Si je devais sélectionner les plus importantes pour ton travail actuel, je garderais celles-ci :

1.

Est-ce qu'on a une visibilité sur la date de livraison des nouvelles bases ?

2.

Quelle version de SQL Server est prévue ?

3.

Est-ce qu'on a déjà une idée de la stratégie de migration ?

4.

Est-ce que vous avez un format spécifique pour la liste de courses ?

5.

Est-ce qu'on doit fournir les scripts DDL déjà convertis en SQL Server ?

6.

Est-ce qu'on peut commencer à adapter les scripts en attendant la livraison de l'infrastructure ?

7.

Est-ce que la recherche vectorielle et la recherche full-text seront disponibles sur la nouvelle infrastructure ?

### 8\. Comment intervenir naturellement pendant la réunion ?

Pour prendre la parole :

« J'ai juste une petite question concernant la partie migration. »

« De mon côté, j'aurais besoin de clarifier un point. »

« J'en profite pour poser une question concernant les scripts SQL. »

Pour présenter ton travail :

« J'ai déjà préparé un premier inventaire de la base DEV, avec les schémas, les tables, les volumes et les types de données. À partir de ça, j'ai préparé une première version de la liste de courses. Je peux vous la partager si besoin. »

Pour confirmer ce que tu as compris :

« D'accord, donc si je comprends bien, de notre côté, on doit préparer les scripts et le DBA va s'occuper de la migration des données, c'est bien ça ? »

Pour conclure :

« OK, c'est clair. Ça me permet de savoir sur quoi je peux avancer de mon côté. »

Mon conseil : essaie surtout de sortir de cette réunion avec une vision claire de ce que tu dois produire, ce que le DBA va prendre en charge et ce que tu peux commencer avant la livraison de l'infrastructure. C'est le plus important à ton stade actuel.
