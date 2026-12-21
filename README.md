# ASN

A sample n8n project for processing shipment files and preparing them for an advance shipment notice (ASN).

The [ASN workflow](setup/workflows/asn.json) is configured to check an SFTP folder every minute, download JSON files, and validate their shipment data. Valid files are moved from `/inbound/new` to `/inbound/pending`; invalid files produce validation errors and do not pass the workflow's filter. The exported workflow is inactive and requires SFTP credentials in n8n.

An example shipment document is available in [docs/proposed-json.json](docs/proposed-json.json).

## Local setup

Docker Compose builds an n8n image with the project's community node and starts a local SFTP server. It expects an existing PostgreSQL database; copy `.env.example` to `.env` and set the connection values for your environment before starting it:

```sh
cp .env.example .env
# Edit .env with the PostgreSQL connection details.
docker compose up --build
```

n8n is exposed at `http://127.0.0.1:5682`, and SFTP at `127.0.0.1:2222`. Import the workflow into n8n and configure its SFTP credentials and required `/inbound/new` and `/inbound/pending` directories.

To upload files to the SFTP server's `/inbound` directory, place them in `content-for-sftp` and run `./content-for-sftp/sync`. Files in that folder are ignored by Git, except for the script.
