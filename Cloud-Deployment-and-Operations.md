| Layer | Verified deployment |
| --- | --- |
| API | Render Free, Frankfurt, pinned application revision, automatic redeploy disabled |
| Database | Dedicated Neon Free PostgreSQL 17 project in Frankfurt |
| Runtime connection | Pooled TLS and two client connections |
| Migration path | Direct verified TLS connection and eight migrations |
| Seed | One Nablus governorate, 12 verified real villages, 24 names, 12 population records and one source |

The recorded final deployment run reported **33 successful HTTPS checks** covering public data, invalid input, access controls, controlled proposal and rejection, audit reconciliation, refresh rotation and logout. Two independent external nodes returned HTTP 200 for Beita. After more than 15 minutes without test traffic, readiness returned HTTP 200 in 17.41 seconds. That wake time is one observation. [Independent Beita checks](https://check-host.net/check-report/5ddc4ff9k591) · [PCBS seed provenance](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/seed/README-real-data.md)

Use [liveness](https://qaryati-academic-demo.onrender.com/health) to check the process and [readiness](https://qaryati-academic-demo.onrender.com/ready) to check its database dependency. Start a read-only demonstration with [Beita](https://qaryati-academic-demo.onrender.com/api/v1/villages/beita) or [Postman](https://documenter.getpostman.com/view/58954837/2sBYPxzWFV). Render can sleep after inactivity and Neon can scale down. First-request time and provider quotas affect availability. The application uses default Express proxy trust, so its rate limiter may be shared across clients behind the proxy. A burst during live verification returned a transient `429`. [Render Free documentation](https://render.com/docs/free) · [Neon plan documentation](https://neon.com/docs/introduction/plans)

For a controlled redeploy, confirm the intended revision and schema compatibility, apply required migrations to the dedicated database through the direct TLS endpoint, then check readiness before re-running public smoke tests. Credentials belong in provider-managed configuration. [Pinned application revision](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/commit/894b0efce325740a957c778ee6ef62059a8a41ee).
.