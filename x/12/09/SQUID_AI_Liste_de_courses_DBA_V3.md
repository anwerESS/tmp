# SQUID AI – Migration PostgreSQL vers SQL Server

## Liste de courses DBA

- Source : PostgreSQL (`aip`)
- Cible envisagée : SQL Server 2025
- Inventaire : DEV

Périmètre proposé : DDL = structure seule, DDL + DATA = structure et données.

## 1. Synthèse du périmètre

| Schéma | Volume DEV | Mode de reprise |
|---|---:|---|
| `bronze` | 35 Mo | DDL – rechargement par batch |
| `silver` | 58 Mo | DDL + DATA – historiques à confirmer |
| `gold` | 19 Mo | DDL + DATA |
| `diamond` | 156 Mo | MyDocs : DDL + DATA ; vecteurs à arbitrer |
| `monitoring` | 6,3 Mo | DDL ou DDL + DATA |
| `admin_db` | 48 Ko | DDL limité à `db_schema_version` + initialisation |
| `public` | 88 Mo | Exclusion partielle ou totale à confirmer |
| `drive_access_management` | 2 279 Mo | Hors périmètre |
| `backup_full_db_20261030` | 2 377 Mo | Hors périmètre |

## 2. Tables à reprendre

### 2.1. Bronze – staging

Structure seule. Données rechargées depuis S3 par les batchs nocturnes (rechargement complet à confirmer).

| Table | Taille DEV | Mode |
|---|---:|---|
| `assignment_list` | 544 Ko | DDL |
| `assignment_entity_list` | 992 Ko | DDL |
| `limitations_user` | 18 Mo | DDL |
| `recommandation_list` | 12 Mo | DDL |
| `entity_referential` | 1,8 Mo | DDL |
| `zone_referential` | 672 Ko | DDL |
| `risk_referential` | 16 Ko | DDL |
| `type_of_assignment_referential` | 64 Ko | DDL |
| `user_partial_rights` | 104 Ko | DDL |

### 2.2. Silver – état et historique

Reprise de l’état courant pour la détection des changements.

| Table | Mode |
|---|---|
| `assignment_list` | DDL + DATA |
| `assignment_entity_list` | DDL + DATA |
| `limitations_user` | DDL + DATA |
| `recommandation_list` | DDL + DATA |
| `entity_referential` | DDL + DATA |
| `zone_referential` | DDL + DATA |
| `type_of_assignment_referential` | DDL + DATA |
| `user_partial_rights` | DDL + DATA |
| 8 tables `*_history` et `permissions_history` | DDL + DATA – historique à confirmer |
| `user_filter_list` | DDL + DATA |

### 2.3. Gold – données métier

| Table | Taille DEV | Mode |
|---|---:|---|
| `assignments` | 15 Mo | DDL + DATA |
| `recommandations` | 2,6 Mo | DDL + DATA |
| `permissions` | 352 Ko | DDL + DATA |
| `users` |  | DDL + DATA |
| `entities` |  | DDL + DATA |
| `zones` |  | DDL + DATA |
| `countries` |  | DDL + DATA |
| `assignment_types` |  | DDL + DATA |
| `attachments` |  | DDL + DATA |
| `entity_filter_config` |  | DDL + DATA |
| `partial_rights` |  | DDL + DATA |
| `assignments_entities` |  | DDL + DATA |
| `assignments_zones` |  | DDL + DATA |
| `recommandations_entities` |  | DDL + DATA |
| `recommandations_zones` |  | DDL + DATA |
| `users_entities` |  | DDL + DATA |
| `users_zones` |  | DDL + DATA |
| `restricted_feature_users` | 40 Ko | DDL + DATA |

Contrôle ligne à ligne de `gold.permissions` (droits applicatifs, données C4).

### 2.4. Diamond – vecteurs et MyDocs

| Table | Taille DEV | Mode |
|---|---:|---|
| `assignment_vector_store` | 88 Mo | À arbitrer |
| `document_vector_store` | 10 Mo | À arbitrer |
| `mydocs_documents` |  | DDL + DATA |
| `mydocs_folders` |  | DDL + DATA |
| `mydocs_folder_documents_mapping` |  | DDL + DATA |
| `mydocs_user_default_folder` |  | DDL + DATA |

Périmètre MyDocs / AIF et stockage vectoriel à confirmer.

### 2.5. Monitoring

| Table | Mode |
|---|---|
| `unified_assignment_stats` | DDL ou DDL + DATA |
| `unified_document_stats` | DDL ou DDL + DATA |
| `unified_transformer_stats` | DDL ou DDL + DATA |
| `unified_ingestion_api_stats` | DDL ou DDL + DATA |

Historique Grafana : reprise à confirmer.

### 2.6. Admin_db

| Table | Mode |
|---|---|
| `db_schema_version` | DDL + initialisation avec la version du schéma SQL Server |

## 3. Exclusions proposées

| Objet | Motif / réserve |
|---|---|
| `backup_full_db_20261030` | Schéma de sauvegarde (2 377 Mo) |
| `drive_access_management` | 2 tables, hors flux SQUID AI identifié à ce stade |
| `diamond.assignment_vector_store_backup` | Sauvegarde (49 Mo) |
| `diamond.test_assignment_vector_store` | Table de test (6,4 Mo) |
| `public` | 29 tables, objets historiques et de test ; dépendances à vérifier |

L’exclusion de `public` reste à confirmer : dépendance de la Gateway à `public.unified_document_stats` (nom non qualifié).

## 4. Points techniques PostgreSQL / SQL Server

| Objet / type PostgreSQL | Reprise SQL Server |
|---|---|
| `IDENTITY`, `SERIAL`, séquences | Conserver les ID existants et ajuster les compteurs après reprise |
| `VARCHAR` sans longueur, `TEXT` | `NVARCHAR(n)` ou `NVARCHAR(MAX)` ; vérifier les longueurs des clés PK/FK et des index |
| `NUMERIC` sans précision | `DECIMAL(p,s)` selon les valeurs existantes |
| `TIMESTAMP`, `TIMESTAMPTZ` | `DATETIME2(6)`, `DATETIMEOFFSET(6)` ; vérifier la gestion des dates et fuseaux |
| `JSONB` | `JSON` si disponible, sinon `NVARCHAR(MAX)` avec validation JSON |
| `ENUM` | Type texte + contrainte `CHECK` : `gold.LIST_TYPE`, `silver.USER_FILTER_TYPE`, `monitoring.LIST_STATUS` |
| `VECTOR(1024)` / pgvector / HNSW | Stockage et indexation vectoriels à définir |
| `tsvector` / index GIN | Full-Text Search ; langues et comportement de recherche à vérifier |
| Colonnes générées | Colonnes calculées ; vérifier les expressions et unités de durée |
| `ON DELETE CASCADE` | Vérifier les chemins de cascade multiples, notamment MyDocs |

Reprise des objets associés : PK, FK, contraintes, index, vues, fonctions, procédures, triggers, séquences et droits, selon le périmètre retenu.

## 5. Configuration cible à confirmer

- Version et édition SQL Server, instance dédiée ou mutualisée, haute disponibilité.
- Nombre de bases par environnement (DEV, INT, PREPROD, PROD), périmètre IGE IT / AIF.
- Collation : casse, accents, Unicode / UTF-8. Vérifier les conflits d’unicité.
- Full-Text Search, type `VECTOR`, index vectoriels et type `JSON` natif, selon les fonctionnalités autorisées.
- Connexion depuis Kubernetes Linux : authentification, TLS, certificats et gestion des secrets.
- Droits : exécution du DDL, lecture/écriture applicative, lecture Grafana.
- Chiffrement au repos (TDE) et exigences de chiffrement des colonnes.
- Flux réseau entre les clusters applicatifs et SQL Server (serveurs et ports).

## 6. Reprise des données

- Méthode de transfert et ordre de reprise des tables.
- Gel ou synchronisation des écritures ; reprise hors batchs nocturnes (01 h 00 – 02 h 30 environ).
- Contrôles après migration : nombre de lignes, intégrité des données, contraintes et permissions.
- Sauvegarde, restauration et retour arrière.
