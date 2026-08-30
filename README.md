# Flask container image for Azure Container Registry

This project packages a minimal Flask HTTP service as a Docker image. It is suitable for practicing local container builds, pushing images to Azure Container Registry (ACR), and deploying the image to a container platform.

## Prerequisites

- Docker
- An Azure subscription and ACR instance for remote publishing
- Azure CLI for registry authentication

## Build from the repository root

The Dockerfile copies files using paths relative to the repository root. From the parent directory of `acr-demo`, run:

```bash
docker build -f acr-demo/Dockerfile -t acr-demo-app:local .
docker run --rm -p 5000:5000 acr-demo-app:local
```

Open `http://localhost:5000/` or run:

```bash
curl http://localhost:5000/
```

## Push to ACR

```bash
az login
az acr login --name <registry-name>
docker tag acr-demo-app:local <registry-name>.azurecr.io/acr-demo-app:1.0.0
docker push <registry-name>.azurecr.io/acr-demo-app:1.0.0
```

Use an immutable version tag in deployments. Grant the target runtime permission to pull from ACR with managed identity/RBAC instead of enabling the registry admin account.

## Project structure

- `app.py` serves a text response on `/` and listens on port 5000.
- `requirements.txt` declares Flask.
- `Dockerfile` builds on `python:3.11-slim`.

## Cleanup

Stop the local container and remove unneeded registry manifests or the temporary registry. Registry storage and Azure compute deployments can incur charges.

## Production considerations

Use a production WSGI server, run as a non-root user, pin dependencies, add a health endpoint, and scan the image before adopting this example in production.
