# SQUID AI – PostgreSQL to SQL Server Migration

## DBA Migration Requirements

- Source: PostgreSQL (`aip`)
- Proposed target: SQL Server 2025
- Inventory: DEV

Proposed scope: DDL = schema only, DDL + DATA = schema and data.

## 1. Migration scope

| Schema | DEV size | Migration scope |
|---|---:|---|
| `bronze` | 35 MB | DDL – reload via batch jobs |
| `silver` | 58 MB | DDL + DATA – historical data to be confirmed |
| `gold` | 19 MB | DDL + DATA |
| `diamond` | 156 MB | MyDocs: DDL + DATA; vector storage to be decided |
| `monitoring` | 6.3 MB | DDL or DDL + DATA |
| `admin_db` | 48 KB | DDL for `db_schema_version` only + initialization |
| `public` | 88 MB | Partial or full exclusion to be confirmed |
| `drive_access_management` | 2,279 MB | Out of scope |
| `backup_full_db_20261030` | 2,377 MB | Out of scope |

## 2. Tables to migrate

### 2.1. Bronze – staging

Schema only. Data reloaded from S3 by nightly batch jobs (full reload to be confirmed).

| Table | DEV size | Mode |
|---|---:|---|
| `assignment_list` | 544 KB | DDL |
| `assignment_entity_list` | 992 KB | DDL |
| `limitations_user` | 18 MB | DDL |
| `recommandation_list` | 12 MB | DDL |
| `entity_referential` | 1.8 MB | DDL |
| `zone_referential` | 672 KB | DDL |
| `risk_referential` | 16 KB | DDL |
| `type_of_assignment_referential` | 64 KB | DDL |
| `user_partial_rights` | 104 KB | DDL |

### 2.2. Silver – current and historical data

Migrate the current state to preserve change detection.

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
| 8 `*_history` tables and `permissions_history` | DDL + DATA – historical data to be confirmed |
| `user_filter_list` | DDL + DATA |

### 2.3. Gold – business data

| Table | DEV size | Mode |
|---|---:|---|
| `assignments` | 15 MB | DDL + DATA |
| `recommandations` | 2.6 MB | DDL + DATA |
| `permissions` | 352 KB | DDL + DATA |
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
| `restricted_feature_users` | 40 KB | DDL + DATA |

Row-by-row validation of `gold.permissions` (application permissions, C4 data).

### 2.4. Diamond – vectors and MyDocs

| Table | DEV size | Mode |
|---|---:|---|
| `assignment_vector_store` | 88 MB | To be decided |
| `document_vector_store` | 10 MB | To be decided |
| `mydocs_documents` |  | DDL + DATA |
| `mydocs_folders` |  | DDL + DATA |
| `mydocs_folder_documents_mapping` |  | DDL + DATA |
| `mydocs_user_default_folder` |  | DDL + DATA |

MyDocs / AIF scope and vector storage to be confirmed.

### 2.5. Monitoring

| Table | Mode |
|---|---|
| `unified_assignment_stats` | DDL or DDL + DATA |
| `unified_document_stats` | DDL or DDL + DATA |
| `unified_transformer_stats` | DDL or DDL + DATA |
| `unified_ingestion_api_stats` | DDL or DDL + DATA |

Grafana historical data: migration to be confirmed.

### 2.6. Admin_db

| Table | Mode |
|---|---|
| `db_schema_version` | DDL + initialization with the SQL Server schema version |

## 3. Proposed exclusions

| Object | Reason / notes |
|---|---|
| `backup_full_db_20261030` | Backup schema (2,377 MB) |
| `drive_access_management` | 2 tables, outside the SQUID AI data flows identified so far |
| `diamond.assignment_vector_store_backup` | Backup (49 MB) |
| `diamond.test_assignment_vector_store` | Test table (6.4 MB) |
| `public` | 29 tables, legacy and test objects; check dependencies |

Exclusion of `public` still to be confirmed: Gateway dependency on `public.unified_document_stats` (unqualified table name in the query).

## 4. PostgreSQL / SQL Server technical points

| PostgreSQL object / type | SQL Server migration |
|---|---|
| `IDENTITY`, `SERIAL`, sequences | Preserve existing IDs and reset counters after migration |
| Unbounded `VARCHAR`, `TEXT` | `NVARCHAR(n)` or `NVARCHAR(MAX)`; check PK/FK and index key lengths |
| `NUMERIC` without precision | `DECIMAL(p,s)` based on existing values |
| `TIMESTAMP`, `TIMESTAMPTZ` | `DATETIME2(6)`, `DATETIMEOFFSET(6)`; check date and time zone handling |
| `JSONB` | `JSON` if available, otherwise `NVARCHAR(MAX)` with JSON validation |
| `ENUM` | String type + `CHECK` constraint: `gold.LIST_TYPE`, `silver.USER_FILTER_TYPE`, `monitoring.LIST_STATUS` |
| `VECTOR(1024)` / pgvector / HNSW | Vector storage and indexing to be defined |
| `tsvector` / GIN indexes | Full-Text Search; check languages and search behavior |
| Generated columns | Computed columns; check expressions and duration units |
| `ON DELETE CASCADE` | Check for multiple cascade paths, especially in MyDocs |

Related objects to migrate within the agreed scope: PKs, FKs, constraints, indexes, views, functions, procedures, triggers, sequences and permissions.

## 5. Target configuration to confirm

- SQL Server version and edition, dedicated or shared instance, high availability.
- Number of databases per environment (DEV, INT, PREPROD, PROD), IGE IT / AIF scope.
- Collation: case sensitivity, accent sensitivity, Unicode / UTF-8. Check for uniqueness conflicts.
- Full-Text Search, `VECTOR` type, vector indexes and native `JSON` type, depending on the features allowed.
- Connectivity from Linux Kubernetes clusters: authentication, TLS, certificates and secrets management.
- Permissions: DDL execution, application read/write access, Grafana read access.
- Encryption at rest (TDE) and column encryption requirements.
- Network connectivity between application clusters and SQL Server (servers and ports).

## 6. Data migration

- Data transfer method and table migration order.
- Write freeze or synchronization; migrate outside nightly batch windows (approximately 01:00–02:30).
- Post-migration checks: row counts, data integrity, constraints and permissions.
- Backup, restore and rollback.
