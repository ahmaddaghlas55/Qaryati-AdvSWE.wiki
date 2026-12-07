| Check | Final recorded outcome |
| --- | --- |
| Jasmine unit and HTTP suite | 155 passing, zero failures |
| PostgreSQL integration, fresh PostgreSQL 17.11 | 80 passing after all eight migrations |
| PostgreSQL integration, populated upgrade | 80 passing and zero normalization mismatches across 1,010 existing names |
| Compose startup and failure path | Migration-gated startup and deliberately failing migration both exercised |
| OpenAPI validation | Redocly CLI 2.87.0 passed static validation |
| Dependency security | Full, high-threshold and production-only npm audit checks recorded zero vulnerabilities during the final validation |
| GitHub Actions | Successful final PR and pinned main runs |

The repository records closure of four earlier moderate development dependency findings. The audit record is tied to the validated dependency graph and advisory snapshot. Static OpenAPI validation checks document structure. The [REST API page](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/wiki/REST-API-Documentation) records known runtime differences. [Final Validation](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/final-validation.md) · [Dependency lock](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/package-lock.json)

Run `npm ci`, `npm run lint`, `npm run typecheck`, `npm test` and `npm run build` in a local checkout. Follow the README for isolated PostgreSQL configuration before running `npm run test:integration`. The CI workflow also builds the application image and runs dependency auditing. [Local commands](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/README.md) · [CI workflow](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/.github/workflows/ci.yml) · [PR CI run](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/actions/runs/47167275463) · [Main CI run](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/actions/runs/47167773069).
