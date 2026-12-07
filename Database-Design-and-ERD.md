The Prisma schema defines 15 PostgreSQL models. The diagrams show each model and its principal relationships. Fact tables carry review metadata, while population and historical event records require a source. Audit entries capture changes with an optional actor so system and legacy actions can be represented. [Database design](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/database.md) · [Prisma schema](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/prisma/schema.prisma)

### Catalog, provenance and identity

```mermaid
erDiagram
    GOVERNORATE ||..o{ VILLAGE : contains
    VILLAGE ||..o{ VILLAGE_NAME : has
    VILLAGE ||..o{ POPULATION_RECORD : records
    VILLAGE ||..o{ HISTORICAL_EVENT : has
    SOURCE |o..o{ VILLAGE_NAME : supports
    SOURCE ||..o{ POPULATION_RECORD : supports
    SOURCE ||..o{ HISTORICAL_EVENT : supports
    APP_USER ||..o{ REFRESH_TOKEN : holds
    APP_USER |o..o{ AUDIT_LOG : acts
```

### Location and other village facts

```mermaid
erDiagram
    VILLAGE ||..o{ VILLAGE_LOCATION : has
    VILLAGE ||..o{ GEOGRAPHIC_RELATION : owns
    VILLAGE |o..o{ GEOGRAPHIC_RELATION : referenced_by
    VILLAGE ||..o{ LANDMARK : has
    VILLAGE ||..o{ CULTURAL_ITEM : has
    VILLAGE ||..o{ ECONOMIC_ACTIVITY : has
    VILLAGE ||..o{ FACILITY : has
```

Each of these six fact types can reference a source and records the submitting user. When present, reviewer and predecessor references support review and historical tracking. [Fact relationships](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/prisma/schema.prisma)

### Migrations

| Migration | Purpose |
| --- | --- |
| `20261001200000_initial` | Initial database schema |
| `20261002170000_add_villages` | Village records |
| `20261002170001_add_villages_reconcile` | Reconcile village schema |
| `20261002172000_villages_updated_at_default` | Set village timestamp default |
| `20261024165729_sources_updated_at_type_index` | Add source timestamp/type indexing |
| `20261128223000_source_aware_domain_workflows` | Source-aware facts and review state |
| `20261129100000_add_remaining_fact_tables` | Remaining fact tables |
| `20261203160000_store_village_name_search_folds` | Stored normalized search columns and indexes |

PostgreSQL enforces audit append-only behavior and indexed uniqueness for applicable current facts. The final search migration rewrites the names table to materialize generated columns and takes an access-exclusive lock. Fresh and populated-upgrade paths were both tested. [Migration SQL](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/tree/894b0efce325740a957c778ee6ef62059a8a41ee/prisma/migrations) · [Validation record](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/final-validation.md).
