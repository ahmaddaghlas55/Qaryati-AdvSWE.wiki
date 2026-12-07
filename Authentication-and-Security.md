| Access level | Responsibilities |
| --- | --- |
| Public | Read published catalog information and operational health endpoints. |
| Contributor | Propose or edit facts where the route authorizes their role and the record state permits the action. |
| Verifier | Review eligible submissions under independent-review rules. |
| Administrator | Manage operations reserved to administrators, including audit queries. |

The API signs access tokens with HS256 and a 15-minute lifetime. It checks the current account and role in the database for protected requests. Passwords use bcrypt with cost 12 and a 72-byte input limit. There is no public registration endpoint. Initial administrator bootstrap applies to an empty user table. [Authentication reference](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/auth-security.md) · [Authentication ADR](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/adr/0010-authentication-tokens-and-hashing.md)

Refresh tokens are opaque 32-byte random values with a seven-day lifetime. PostgreSQL stores SHA-256 digests. Rotation executes at serializable isolation, revokes the old token and records the replacement relationship. Detected reuse revokes the account's refresh sessions. The replacement identifier is not enforced by a physical foreign key and the digest column has no unique constraint. [Prisma schema](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/prisma/schema.prisma)

The live service takes secrets through the hosting configuration. The study workflow keeps credentials and tokens private. When querying audit entries for a review, filter by entity ID to cover the singular and plural entity labels observed during live verification. [Append-only audit ADR](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/adr/0004-append-only-audit-log.md) · [Cloud operations](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/wiki/Cloud-Deployment-and-Operations).
