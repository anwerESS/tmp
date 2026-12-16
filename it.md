J'ai écouté les deux enregistrements (la réunion de 31 minutes avec les autres équipes et le petit point interne de 1 min 48 avec Donatien).

J'ai bien compris le sujet et surtout ce que Donatien attend de toi en tant que Tech Lead sur le périmètre LEGAL.

**Il te confie le pilotage technique de la migration de Nexus vers JFrog Artifactory pour l'application MDB CORE.**

Tu vas devoir coordonner plusieurs équipes, comprendre le fonctionnement actuel et accompagner la mise en place de la nouvelle solution.

# 1. Comprendre le contexte du projet

Le titre de la réunion est :

> [MDB CORE] WAR files Upload : Migration from Nexus to JFrog Artifactory

MDB CORE est une application pour laquelle vous recevez des packages livrés par un éditeur externe. Donatien mentionne notamment Legal Suite.

L'éditeur vous fournit des fichiers `.war`, qui contiennent l'application Java prête à être déployée.

Par exemple :

```text
mdb-core-2.5.0.war
mdb-core-2.5.1.war
mdb-core-2.6.0.war
```

Ces noms sont fictifs, pour illustrer le principe.

Votre équipe doit ensuite déployer ces packages sur les différents environnements internes de la banque.

## Les outils utilisés

| Outil | Rôle |
|---|---|
| **Nexus** | Stockage actuel des packages WAR |
| **JFrog Artifactory** | Futur outil de stockage des packages |
| **Master Deploy** | Outil interne permettant les déploiements |
| **FileZilla** | Transfert manuel des fichiers vers un serveur |
| **GitLab CI / Jenkins** | Automatisation potentielle du processus |
| **LDAP** | Authentification avec les identifiants de l'entreprise |

# 2. Comment ça fonctionnait avant ?

Avant l'apparition du problème, votre équipe était autonome.

```mermaid
flowchart TD
    A["Éditeur Legal Suite"] --> B["Réception du fichier WAR"]
    B --> C["Upload manuel dans Nexus"]
    C --> D["Master Deploy"]
    D --> E["INT"]
    D --> F["UAT / Préproduction"]
    D --> G["Production"]
    style C fill:#dbeafe,color:#111
    style D fill:#dcfce7,color:#111
```

Le fonctionnement était relativement simple.

1. L'éditeur livre une nouvelle version.
2. Votre équipe récupère le fichier WAR.
3. Elle dépose le fichier dans Nexus.
4. Le fichier devient disponible dans Master Deploy.
5. Elle lance le déploiement sur l'environnement souhaité.

Votre équipe pouvait effectuer ces opérations de manière autonome.

# 3. Quel est le problème actuellement ?

Depuis cet été, votre équipe rencontre un problème lors de l'upload des fichiers dans Nexus.

Lorsqu'un membre de votre équipe dépose un fichier, Nexus affiche un message de succès du type :

> File successfully uploaded.

Mais lorsqu'il ouvre Master Deploy, **le fichier n'apparaît pas**.

Il devient donc impossible de poursuivre le déploiement normalement.

## Pourquoi ça ne fonctionne plus ?

L'équipe technique a déjà effectué plusieurs investigations.

- Test avec des comptes Active Directory.
- Création d'un compte local Nexus.
- Test depuis leurs propres postes de travail.
- Consultation des logs.

Depuis leurs postes, cela fonctionne. Depuis certains postes de votre équipe, cela ne fonctionne pas.

Plusieurs hypothèses ont été évoquées :

- Firewall.
- Proxy.
- Restrictions réseau.
- Différences de configuration des postes.
- Problème de permissions.

**La cause exacte n'a pas été identifiée.**

## Le contournement actuel

Aujourd'hui, votre équipe est obligée de procéder ainsi :

```mermaid
flowchart TD
    A["Réception du WAR"] --> B["FileZilla"]
    B --> C["Répertoire temporaire du serveur INT"]
    C --> D["Envoi d'un mail à l'équipe WAS"]
    D --> E["Intervention manuelle de l'équipe WAS"]
    E --> F["Nexus"]
    F --> G["Master Deploy"]
    G --> H["Déploiement"]
    style D fill:#fee2e2,color:#991b1b
    style E fill:#fee2e2,color:#991b1b
```

C'est ce qui dérange Donatien et Claude.

À chaque livraison, votre équipe doit solliciter une autre équipe, envoyer des mails et attendre son intervention.

**L'objectif principal est de retrouver l'autonomie sur les déploiements.**

# 4. Pourquoi migrer vers JFrog ?

Pendant la réunion, les équipes ont expliqué que Nexus allait être progressivement décommissionné (*decommissioned*).

La date exacte n'est pas encore connue.

JFrog Artifactory devient la solution standard de la banque pour la gestion des artefacts.

Les participants ont donc décidé de concentrer leurs efforts sur la migration vers JFrog.

La décision est confirmée à la fin de la réunion par Claude et Donatien.

## Architecture cible

```mermaid
flowchart TD
    A["Éditeur Legal Suite"] --> B["Réception du WAR"]
    B --> C["Upload dans JFrog Artifactory"]
    C --> D["Contrôles de sécurité et promotion"]
    D --> E["Master Deploy"]
    E --> F["INT"]
    E --> G["UAT / Préproduction"]
    E --> H["Production"]
    style C fill:#dcfce7,color:#166534
    style D fill:#dcfce7,color:#166534
    style E fill:#dbeafe,color:#1e40af
```

Point important confirmé pendant la réunion :

**Master Deploy reste l'outil de déploiement, y compris en production.**

Seule la partie concernant le dépôt et la récupération des packages évolue.

| Composant | Avant | Après |
|---|---|---|
| Application MDB CORE | Identique | Identique |
| Fichier WAR | Identique | Identique |
| Repository | Nexus | JFrog Artifactory |
| Déploiement | Master Deploy | Master Deploy |
| Jobs Master Deploy | Configuration Nexus | Configuration JFrog |
| Upload | Manuel | Manuel ou automatisé, à définir |

# 5. Les deux solutions décidées pendant la réunion

C'est la partie la plus importante pour toi.

Donatien distingue deux chantiers.

## A. Short term — Solution à court terme

En attendant que JFrog soit disponible, l'équipe WAS propose de créer un job temporaire dans Master Deploy.

Le principe est le suivant :

```mermaid
flowchart TD
    A["Réception du WAR"] --> B["Dépôt via FileZilla"]
    B --> C["Répertoire du serveur INT"]
    C --> D["Lancement du job Master Deploy"]
    D --> E["Récupération automatique du WAR"]
    E --> F["Package disponible dans Master Deploy"]
    F --> G["Déploiement"]
    style D fill:#fef3c7,color:#92400e
    style E fill:#dcfce7,color:#166534
```

L'équipe WAS va étudier la création de ce job pour éviter les interventions manuelles à chaque livraison.

### Ce que tu dois faire

Tu dois récupérer et communiquer à l'équipe WAS :

- Le nom du serveur de référence MDB CORE.
- Le chemin exact du répertoire où les fichiers WAR sont déposés.
- Idéalement, un exemple de nom de fichier WAR.

Par exemple, avec des informations fictives :

```text
Application : MDB CORE
Environment : INT
Server      : SERVER-MDB-INT01
Directory   : /tmp/mdbcore/
Package     : mdb-core-2.5.0.war
```

Dans la réunion, Donatien évoque un répertoire temporaire sur le serveur INT1, mais il précise qu'il faut vérifier le chemin exact.

**C'est ta première action concrète.**

En attendant la création du job, l'équipe WAS a également indiqué qu'elle pouvait continuer à vous aider sur simple demande par mail ou Teams, sans exiger de ticket METIS pour ce problème.

---

## B. Long term — Solution définitive

Il faut mettre en place JFrog Artifactory pour MDB CORE et le connecter à Master Deploy.

C'est le chantier technique principal que Donatien te confie.

Tu dois organiser les étapes suivantes :

1. Contacter les responsables de JFrog.
2. Demander la création des repositories.
3. Comprendre le processus d'upload.
4. Mettre en place les droits nécessaires.
5. Faire intervenir l'équipe WAS.
6. Adapter les jobs Master Deploy.
7. Tester le nouveau fonctionnement.
8. Valider l'autonomie de votre équipe.

# 6. Les trois repositories JFrog évoqués

Vers la 17ᵉ minute de la réunion, l'intervenant explique que leur configuration JFrog prévoit trois repositories.

| Repository | Utilisation annoncée |
|---|---|
| **Scratch** | Développement interne et premiers tests |
| **Staging** | Intégration et validation |
| **Stable** | Packages validés et stabilisés |

Il parle également de **promotion des artefacts** (*artifact promotion*).

## C'est quoi une promotion ?

Prenons l'exemple d'un fichier :

```text
mdb-core-2.5.0.war
```

Le principe pourrait être le suivant, sous réserve de confirmer le processus interne applicable aux livraisons éditeur.

```mermaid
flowchart TD
    A["WAR fourni par l'éditeur"] --> B["Scratch"]
    B --> C["Contrôles de sécurité"]
    C --> D{"Contrôles validés ?"}
    D -->|Oui| E["Staging"]
    D -->|Non| F["Analyse et correction"]
    E --> G["Validation"]
    G --> H["Stable"]
    H --> I["Master Deploy"]
    style B fill:#e2e8f0,color:#111
    style E fill:#fef3c7,color:#111
    style H fill:#dcfce7,color:#111
    style F fill:#fee2e2,color:#111
```

Les contrôles évoqués pendant la réunion concernent notamment :

- Les vulnérabilités.
- Les virus.
- L'intégrité des packages.

La promotion consiste à faire passer une version d'un niveau de validation au suivant.

Comme MDB CORE est livré par un éditeur externe, il faudra demander si le passage par Scratch est nécessaire et comment gérer les packages déjà compilés.

# 7. Quelles équipes dois-tu contacter ?

J'ai identifié plusieurs interlocuteurs pendant la réunion.

| Interlocuteur | Responsabilité | Ce que tu dois lui demander |
|---|---|---|
| **Donatien** | Connaissance du fonctionnement actuel | Démonstration, accès, contexte |
| **Sarah / Maureen** (prénoms à confirmer) | Manipulation actuelle des packages | Serveur, répertoire, procédure FileZilla |
| **Antoine** | Contact technique connaissant l'existant | Accompagnement sur la migration |
| **Native Team** (nom entendu à confirmer) | Mise à disposition des repositories JFrog | Création, accès, configuration, promotion |
| **Software Factory** | Outillage CI/CD | GitLab CI, Jenkins, automatisation éventuelle |
| **WAS / Middleware** | Configuration des jobs Master Deploy | Job temporaire et raccordement à JFrog |
| **Toi** | Pilotage technique côté LEGAL | Coordination, suivi, tests et validation |

### Pourquoi Antoine est important ?

Pendant la réunion, Donatien explique qu'il connaît déjà Antoine et que celui-ci avait participé à la mise en place de la solution précédente.

Dans le deuxième audio, ton interlocuteur commence par :

> Donc il doit bien connaître le sujet.

Il fait très probablement référence à Antoine, même si le début de votre échange interne manque.

Je te conseille donc de commencer par lui après ton point avec Donatien.

Les coordonnées des équipes ont été partagées dans le chat Teams de la réunion.

# 8. Comment connecter JFrog à Master Deploy ?

Il y a un détail technique très important vers la 21ᵉ minute.

L'équipe WAS explique qu'une fois le repository créé, elle vous communiquera un **Service Account** (compte de service).

Il faudra donner à ce compte un accès en lecture seule (*read-only*) sur le repository JFrog concerné.

```mermaid
flowchart LR
    A["Équipe LEGAL"] -->|Upload| B["JFrog Artifactory"]
    C["Master Deploy"] -->|Lecture via compte de service| B
    C --> D["Serveurs applicatifs"]
    style B fill:#dcfce7,color:#166534
    style C fill:#dbeafe,color:#1e40af
```

Par exemple :

| Compte | Permissions envisagées |
|---|---|
| Équipe LEGAL | Upload et lecture selon les droits accordés |
| Compte de service Master Deploy | Lecture seule |
| Administrateurs JFrog | Administration des repositories |

L'équipe WAS pourra ensuite modifier ses jobs pour récupérer les packages depuis JFrog.

### Combien de temps cela va prendre ?

Donatien a posé explicitement la question.

L'équipe WAS a répondu :

> It's about just one day task for us.

Donatien a ensuite demandé :

> One day for all environments?

Réponse :

> Yeah, one day for all environments.

Donc **environ une journée de travail pour adapter les jobs Master Deploy sur l'ensemble des environnements**, une fois les repositories disponibles et les accès en place.

Ce délai concerne uniquement leur intervention. La durée totale de la migration reste à déterminer.

# 9. Ce que Donatien te demande exactement dans le deuxième audio

J'ai repris les passages importants de votre échange interne.

### De 00:06 à 00:27

> L'idée, ça serait de lui expliquer un peu le problème qu'on a sur la partie Nexus, la partie upload, et du coup contacter les différentes équipes pour la mise en place dans JFrog pour les nouveaux packages à venir, donc créer un repository pour que ça soit connecté directement à l'outil Master Deploy.

**Traduction en tâches pour toi :**

- Expliquer le problème existant à Antoine, probablement.
- Contacter les équipes responsables de JFrog.
- Organiser la création du repository.
- Organiser la connexion avec Master Deploy.

### De 00:28 à 00:34

> Après, si tu veux, on peut se prendre un petit temps pour que je te montre comment c'est fait.

Il te propose une démonstration du fonctionnement actuel.

**Je te recommande fortement d'accepter.**

### De 00:38 à 01:02

Il explique que :

- Tu devrais déjà avoir accès à Master Deploy grâce au groupe LEGAL.
- Tu peux utiliser tes identifiants LDAP.
- Pour Nexus, il doit vérifier comment les utilisateurs se connectent actuellement, car certains utilisent un compte générique.

### De 01:04 à 01:21

> Pour la partie short term dont on a parlé, on va leur fournir justement le répertoire depuis lequel il faudra aller télécharger le fichier pour qu'il apparaisse dans Master Deploy.

Il parle ici du job temporaire à mettre en place avec l'équipe WAS.

### De 01:22 à 01:30

> Je veux bien que tu prennes ça en charge, et si tu as des questions, on peut voir ensemble.

C'est la confirmation qu'il te délègue le sujet.

# 10. Ton plan d'action concret

Voici l'ordre dans lequel je te conseille de travailler.

## Étape 1 — Comprendre l'existant avec Donatien

**Priorité immédiate**

Organise un point de 30 minutes avec lui.

Demande-lui de te montrer :

- [ ] L'interface Nexus.
- [ ] Le repository actuel MDB CORE.
- [ ] L'interface Master Deploy.
- [ ] Les jobs existants.
- [ ] La procédure actuelle d'upload d'un WAR.
- [ ] Le serveur INT utilisé.
- [ ] Le répertoire temporaire.
- [ ] Les contacts partagés dans le chat Teams.
- [ ] Un exemple de package livré par l'éditeur.

### Message Teams à Donatien

> Hello Donatien,  
> Comme évoqué tout à l'heure, est-ce qu'on peut se prévoir un petit point de 30 minutes pour que tu me montres le fonctionnement actuel de Nexus et de Master Deploy sur MDB CORE ?  
> Ça me permettra de bien comprendre l'existant avant de contacter les différentes équipes et de lancer les démarches pour JFrog.

## Étape 2 — Vérifier tes accès

| Accès | Action |
|---|---|
| Master Deploy | Tester avec tes identifiants LDAP |
| Nexus | Vérifier avec Donatien |
| JFrog | Vérifier si tu disposes déjà d'un accès |
| Serveur INT | Identifier le serveur et vérifier les accès nécessaires |
| FileZilla | Comprendre la configuration utilisée actuellement |
| Teams | Récupérer les contacts de la réunion |

## Étape 3 — Traiter la solution temporaire

Une fois le chemin récupéré et vérifié, contacte l'équipe WAS.

### Message en anglais

> Hi,  
> Following our meeting regarding the MDB CORE WAR file upload issue, please find below the server details and the directory where we currently upload the WAR files.
>
> Server: [server name]  
> Directory: [directory path]
>
> Could you please check if you can create a temporary Master Deploy job to retrieve the WAR files directly from this directory until the migration to JFrog is completed?
>
> Thanks for your help.

## Étape 4 — Contacter Antoine

### Message Teams en français

> Bonjour Antoine,  
> Je suis Anouar, Tech Lead sur le périmètre LEGAL. Je reprends le sujet de la migration de Nexus vers JFrog Artifactory pour l'application MDB CORE.
>
> Actuellement, nous rencontrons un problème lors de l'upload des fichiers WAR dans Nexus. L'upload semble fonctionner, mais les fichiers ne sont pas visibles dans Master Deploy.
>
> Suite à un échange avec l'équipe WAS, nous souhaitons mettre en place un repository JFrog et le connecter à Master Deploy.
>
> Est-ce que tu serais disponible pour un petit point afin de nous orienter sur les démarches à suivre et les équipes à contacter ?
>
> Merci !

## Étape 5 — Demander la création des repositories

Voici les informations que tu devras obtenir ou préparer.

| Information | Valeur |
|---|---|
| Application | MDB CORE |
| Périmètre | LEGAL |
| Type d'artefact | WAR |
| Origine | Éditeur externe |
| Repository actuel | Nexus |
| Repository cible | JFrog Artifactory |
| Type de repository | Generic ou Maven, à confirmer |
| Mode d'upload | À définir |
| Consommateur | Master Deploy |
| Compte de service | À fournir par WAS |
| Permissions Master Deploy | Read-only |
| Processus de promotion | À confirmer |
| Reprise des anciennes versions | À clarifier |

## Étape 6 — Organiser le raccordement et les tests

Une fois les repositories créés :

- [ ] Récupérer les URL des repositories.
- [ ] Vérifier les droits de ton équipe.
- [ ] Tester l'upload d'un package de test autorisé.
- [ ] Récupérer le compte de service auprès de WAS.
- [ ] Faire attribuer les droits de lecture.
- [ ] Demander à WAS d'adapter les jobs Master Deploy.
- [ ] Vérifier que le WAR apparaît dans Master Deploy.
- [ ] Tester un déploiement en INT avec l'équipe.
- [ ] Valider le fonctionnement sur les autres environnements selon les procédures internes.
- [ ] Documenter la nouvelle procédure.

# 11. Est-ce que tu dois développer un pipeline GitLab CI/CD ?

**Pas forcément.**

Pendant la réunion, deux possibilités ont été évoquées.

| Solution | Complexité | Principe |
|---|---|---|
| Upload manuel JFrog | Faible | Déposer le WAR depuis l'interface JFrog |
| Pipeline GitLab CI | Moyenne | Automatiser la publication du WAR |
| Jenkins | Moyenne | Automatiser la publication via un job |

Personnellement, compte tenu du fait que les WAR sont fournis par un éditeur externe, je commencerais par vérifier si un upload manuel dans JFrog est possible et conforme aux standards internes.

Ensuite, tu pourras étudier l'automatisation avec Software Factory.

La création d'un pipeline GitLab CI/CD n'a pas été explicitement demandée pendant cette réunion.

# 12. Les questions pertinentes à poser en tant que Tech Lead

Pour ton prochain point avec Antoine ou l'équipe JFrog, voici les questions que je te recommande.

### Concernant JFrog

- Quelle est la procédure pour demander la création d'un repository JFrog ?
- Est-ce qu'il existe déjà un repository pour MDB CORE ?
- Est-ce qu'on doit créer un repository de type Generic ou Maven pour les fichiers WAR ?
- Est-ce qu'on peut uploader directement les fichiers depuis l'interface JFrog ?
- Est-ce qu'un pipeline CI/CD est obligatoire ?
- Est-ce qu'on peut avoir un exemple de configuration d'une autre application ayant déjà réalisé cette migration ?

### Concernant les packages éditeur

- Comme les WAR sont livrés directement par un éditeur externe, quel est le processus de promotion à suivre ?
- Est-ce qu'on doit passer systématiquement par Scratch, Staging et Stable ?
- Comment sont gérés les contrôles de sécurité ?
- Que se passe-t-il si une vulnérabilité est détectée dans un package fourni par l'éditeur ?

### Concernant la migration

- Est-ce qu'on doit également migrer l'historique des packages présents dans Nexus ou uniquement les nouvelles versions ?
- Comment pourra-t-on effectuer un rollback vers une ancienne version ?
- Est-ce qu'il existe une date prévisionnelle de décommissionnement de Nexus ?

### Concernant Master Deploy

- Quel repository Master Deploy doit-il utiliser pour chaque environnement ?
- Est-ce qu'un seul compte de service suffit pour tous les environnements ?
- Quels sont les prérequis pour que l'équipe WAS puisse adapter les jobs ?

# 13. Ce que tu peux dire au daily demain

Version naturelle, simple et professionnelle :

> Hier, j'ai participé à une réunion avec Donatien et les équipes Middleware concernant la migration de Nexus vers JFrog pour MDB CORE.
>
> Aujourd'hui, on rencontre un problème lors de l'upload des fichiers WAR dans Nexus. Les fichiers ne sont plus visibles dans Master Deploy, ce qui oblige l'équipe à passer par l'équipe WAS à chaque livraison.
>
> On a identifié deux actions. À court terme, on va voir avec l'équipe WAS pour mettre en place un job temporaire qui permettra de récupérer directement les fichiers depuis le serveur.
>
> Et en parallèle, je vais prendre en charge le sujet de la migration vers JFrog. Je vais commencer par faire un point avec Donatien pour comprendre l'existant, vérifier mes accès et contacter les équipes concernées pour la création du repository.

---

# 14. Mon avis sur ce sujet par rapport à ton rôle

C'est typiquement un sujet de Tech Lead transverse, qui correspond bien à tes responsabilités chez CA-CIB.

Tu as déjà les compétences techniques nécessaires avec ton expérience Java, GitLab CI/CD, Jenkins, Maven et DevOps.

Ce qu'il te reste principalement à découvrir, ce sont les outils internes de la banque et les responsabilités de chaque équipe.

| Responsabilité | Est-ce à toi de le faire ? |
|---|---|
| Comprendre l'architecture actuelle | ✅ Oui |
| Identifier les prérequis | ✅ Oui |
| Contacter les différentes équipes | ✅ Oui |
| Piloter la migration | ✅ Oui |
| Demander la création des repositories | ✅ Oui |
| Administrer toi-même JFrog | À la charge de l'équipe habilitée |
| Créer le job temporaire Master Deploy | Équipe WAS |
| Modifier les jobs Master Deploy | Équipe WAS |
| Développer un pipeline CI/CD | À déterminer |
| Coordonner les tests | ✅ Oui |
| Valider le fonctionnement final | ✅ Avec les équipes |
| Documenter la solution | ✅ Recommandé |

**À ta place, demain matin, je commencerais par trois choses :**

1. Faire le point de démonstration avec Donatien.
2. Récupérer le serveur et le répertoire pour débloquer la solution temporaire.
3. Contacter Antoine pour lancer la migration JFrog en parallèle.

Tu pourras ainsi avancer sur les deux chantiers sans attendre que l'un soit terminé pour commencer l'autre.

---

Titre : [MDB CORE] Migration from Nexus to JFrog Artifactory

Description :

As Nexus will be decommissioned soon, we need to migrate MDB CORE WAR and ZIP files to JFrog Artifactory.

Next steps :

- Review the current deployment process.
- Contact the JFrog team to create and configure the repository.
- Coordinate with the WAS RUN team to update the existing MasterDeploy jobs.
- Test and validate the deployment.

In the meantime, a temporary solution for uploading files through MasterDeploy is being discussed.