The directory lists all **43 operations** from the pinned OpenAPI specification, reconciled with routing and access rules. Success codes describe the normal successful response. Paths starting with `/api/v1` resolve against the public HTTPS base. Public examples use read-only requests. [OpenAPI](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/api/openapi.yaml) · [Route implementation](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/tree/894b0efce325740a957c778ee6ef62059a8a41ee/src/modules) · [Public Postman](https://documenter.getpostman.com/view/58954837/2sBYPxzWFV)

| Representative public request | Expected result |
| --- | --- |
| [GET /health](https://qaryati-academic-demo.onrender.com/health) | `200` and process liveness |
| [GET /api/v1/villages/beita](https://qaryati-academic-demo.onrender.com/api/v1/villages/beita) | `200` and the published Beita village |
| [GET /api/v1/villages/beita/population](https://qaryati-academic-demo.onrender.com/api/v1/villages/beita/population) | `200` and the published population history |
| [GET /api/v1/governorates/nablus-real/villages](https://qaryati-academic-demo.onrender.com/api/v1/governorates/nablus-real/villages) | `200` and a village list scoped to the seeded Nablus governorate |
| [GET /api/v1/sources](https://qaryati-academic-demo.onrender.com/api/v1/sources) | `200` and the source list |

```http
GET /health HTTP/1.1
Host: qaryati-academic-demo.onrender.com
Accept: application/json
```

```json
{"status":"Alive"}
```

### Operations

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `GET` | `/health` | Process liveness | Public | 200 |
| `GET` | `/ready` | Database readiness | Public | 200 |

### Governorates

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/governorates` | List governorates | Public | 200 |
| `GET` | `/api/v1/governorates/{slug}/villages` | List public villages in a governorate | Public | 200 |
| `GET` | `/api/v1/governorates/{slug}` | Get governorate | Public | 200 |

### Villages and names

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/villages` | List public villages | Public | 200 |
| `GET` | `/api/v1/villages/{slug}` | Get public village detail | Public | 200 |
| `GET` | `/api/v1/villages/{slug}/names` | Get current verified village names | Public | 200 |
| `GET` | `/api/v1/villages/{slug}/names/history` | Get public verified and superseded village name history | Public | 200 |

### Population

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/villages/{slug}/population/report` | Summarize population records between two dates | Public | 200 |
| `GET` | `/api/v1/villages/{slug}/population` | List verified population records for a public village | Public | 200 |

### History

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/villages/{slug}/events` | List verified and superseded public historical events | Public | 200 |

### Heritage

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/villages/{slug}/landmarks` | List verified public landmarks | Public | 200 |
| `GET` | `/api/v1/villages/{slug}/cultural-items` | List verified public cultural items | Public | 200 |

### Economy and facilities

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/villages/{slug}/economic-activities` | List verified public economic activities | Public | 200 |
| `GET` | `/api/v1/villages/{slug}/facilities` | List verified public facilities | Public | 200 |

### Sources

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/sources` | List sources | Public | 200 |
| `GET` | `/api/v1/sources/{id}` | Get source detail | Public | 200 |
| `POST` | `/api/v1/sources` | Create validated source metadata | Bearer | 201 |

### Geocoding

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/villages/{slug}/geocode` | Suggest external coordinates for a public village without overwriting stored coordinates | Bearer | 200 |

### Authentication and user roles

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/auth/login` | Authenticate with email and password | Email and password | 200 |
| `POST` | `/api/v1/auth/refresh` | Rotate a refresh token | Refresh token | 200 |
| `POST` | `/api/v1/auth/logout` | Revoke a refresh token | Refresh token | 200 |
| `GET` | `/api/v1/auth/me` | Get the authenticated user | Bearer | 200 |
| `PATCH` | `/api/v1/users/{id}/role` | Change a user's role | Bearer · Admin | 200 |

### Submissions · creation and editing

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/villages` | Submit a village proposal | Bearer | 201 |
| `POST` | `/api/v1/villages/{slug}/names` | Submit a village name proposal | Bearer | 201 |
| `POST` | `/api/v1/villages/{slug}/population` | Submit a population record proposal | Bearer | 201 |
| `POST` | `/api/v1/villages/{slug}/events` | Submit a historical event proposal | Bearer | 201 |
| `PATCH` | `/api/v1/submissions/villages/{id}` | Edit the contributor's own pending village proposal | Bearer · proposal owner | 200 |
| `PATCH` | `/api/v1/submissions/village-names/{id}` | Edit an own pending village-name proposal | Bearer · proposal owner | 200 |
| `PATCH` | `/api/v1/submissions/population-records/{id}` | Edit an own pending population proposal | Bearer · proposal owner | 200 |
| `PATCH` | `/api/v1/submissions/historical-events/{id}` | Edit an own pending historical-event proposal | Bearer · proposal owner | 200 |

### Submissions · removal and restoration

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `DELETE` | `/api/v1/submissions/villages/{id}` | Soft-delete a village | Bearer · Verifier or Admin | 204 |
| `POST` | `/api/v1/submissions/villages/{id}/restore` | Restore a soft-deleted village | Bearer · Verifier or Admin | 200 |
| `DELETE` | `/api/v1/submissions/village-names/{id}` | Soft-delete a village name | Bearer · Verifier or Admin | 204 |
| `POST` | `/api/v1/submissions/village-names/{id}/restore` | Restore a soft-deleted village name | Bearer · Verifier or Admin | 200 |
| `DELETE` | `/api/v1/submissions/population-records/{id}` | Soft-delete a population record | Bearer · Verifier or Admin | 204 |
| `POST` | `/api/v1/submissions/population-records/{id}/restore` | Restore a soft-deleted population record | Bearer · Verifier or Admin | 200 |
| `DELETE` | `/api/v1/submissions/historical-events/{id}` | Soft-delete a historical event | Bearer · Verifier or Admin | 204 |
| `POST` | `/api/v1/submissions/historical-events/{id}/restore` | Restore a soft-deleted historical event | Bearer · Verifier or Admin | 200 |

### Verification and audit

| Method | Endpoint | Description | Access | Success Status |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/{resource}/{id}/review` | Approve, reject, or dispute a submitted fact | Bearer · Verifier or Admin¹ | 200 |
| `GET` | `/api/v1/audit-log` | List append-only audit entries | Bearer · Verifier or Admin | 200 |


### Known contract differences

The population list and report schemas declare some identifiers as integers, while corresponding runtime identifiers are strings. Eight delete and restore operations omit possible `400` and `409` responses from the published contract. Check live response types and handle the documented and observed errors when building a client. Authenticated operations require the relevant application credentials. [OpenAPI contract](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/api/openapi.yaml) · [Current public API guide](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/api/current-public-api.md).
