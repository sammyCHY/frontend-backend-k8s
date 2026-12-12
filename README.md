# Frontend and Backend Deployment on Kubernetes

A sample frontend and Node.js backend organized for deployment to Kubernetes, with a MySQL component and configuration supplied through ConfigMap and Secret resources.

## Repository contents

- `frontend/` — web client and container build files.
- `backend/` — API application, Dockerfile, and Kubernetes resources.
- `kind-config.yaml` — Kind cluster configuration.
- `namespace.yaml` — project namespace.
- `image/` — screenshots from the deployment exercise.

## Run the lab

Create a local Kind cluster using the included configuration, then review the manifests and image names before applying them. Build the frontend and backend images according to their Dockerfiles and load them into the local cluster.

The repository README and manifests are the source of truth for ports, service names, and deployment order.

## Security

The Secret manifest is for demonstration only. Replace any sample values locally and never commit real passwords or database credentials. Do not reuse the sample configuration outside a disposable environment.

## Project context

A hands-on Kubernetes learning project, not a production workload claim.
