Qaryati is a layered modular monolith. One Express application hosts operations and versioned domain routes. Controllers translate HTTP input and output, services own business rules, and repository interfaces isolate persistence. Prisma handles standard database access. Targeted SQL covers operations such as optimized search and transactional review. [Architecture reference](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/architecture.md) · [Prisma decision](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/adr/0005-orm-choice.md)

```mermaid
flowchart LR
    Client["Client or Postman"] --> HTTP["Express routes and middleware"]
    HTTP --> Controllers["Controllers and validation"]
    Controllers --> Services["Module services"]
    Services --> Repos["Repository interfaces"]
    Repos --> Prisma["Prisma and targeted SQL"]
    Prisma --> DB[("PostgreSQL")]
    Services --> Geo["Geocoding adapter"]
    Geo --> OSM["Nominatim"]
```

| Responsibility | Modules and boundaries |
| --- | --- |
| Public catalog | Governorate and village reads, search, historical views, population reporting and source reads |
| Governed writes | Fact proposals, review transactions, soft deletion and restoration |
| Identity | Login, bearer authentication, role checks and refresh-session rotation |
| Cross-cutting services | Input validation, error handling, logging, rate limiting, audit persistence and health checks |

Render runs the application process, while Neon hosts PostgreSQL. The geocoding adapter calls Nominatim for an authenticated suggestion workflow. Its cache and pacing are process-local. [Domain Workflows](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/wiki/Domain-Workflows) · [Cloud Deployment and Operations](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/wiki/Cloud-Deployment-and-Operations) · [External API Integration](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/wiki/External-API-Integration).
