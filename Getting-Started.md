## Use the public demo

Open the [live health check](https://qaryati-academic-demo.onrender.com/health) and [database readiness check](https://qaryati-academic-demo.onrender.com/ready), then try [villages in Nablus](https://qaryati-academic-demo.onrender.com/api/v1/governorates/nablus-real/villages). Public reads work without an account. The Free instance may take longer to respond after inactivity. [Cloud Deployment and Operations](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/wiki/Cloud-Deployment-and-Operations)

```bash
curl -fsS 'https://qaryati-academic-demo.onrender.com/api/v1/villages/beita'
```

## Start a local instance

Use Node.js 22.13 or later in the Node 22 line and Docker with Compose. Run these commands from a fresh checkout. In PowerShell, use `Copy-Item .env.example .env` in place of `cp`. Set your own values in the local environment file before starting the stack. [Repository setup instructions](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/README.md)

```bash
git clone https://github.com/ahmaddaghlas55/Qaryati-AdvSWE.git
cd Qaryati-AdvSWE
git checkout 894b0efce325740a957c778ee6ef62059a8a41ee
cp .env.example .env
# Configure .env privately before starting.
docker compose up --build --wait
curl -fsS http://localhost:3000/health
curl -fsS http://localhost:3000/ready
```

Compose starts PostgreSQL and applies migrations before the API starts. PostgreSQL uses host port `5434` and `db:5432` inside the container network. For an optional local sample of real records, follow the PCBS seed instructions after migration and application-user bootstrap. The local database starts independently of the public demo. [Compose definition](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docker-compose.yml) · [Seed instructions](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/seed/README-real-data.md).
