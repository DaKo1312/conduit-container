# Conduit Container

Containerized version of Conduit, a blogging platform with a Django REST API (`backend/`) and an Angular client (`frontend/`). Each part has a multi-stage Dockerfile, and `docker-compose.yaml` runs frontend, backend and a PostgreSQL database together, so the whole application starts with one command.

A GitHub Actions workflow (`.github/workflows/deployment.yaml`) deploys the application automatically: on every push it builds both images on GitHub, pushes them to the GitHub Container Registry (GHCR) and starts them on a cloud VM over SSH. Nothing is built on the VM.

| Path | Content |
|------|---------|
| `backend/Dockerfile` | Multi-stage build on `python:3.6-slim`, runs the migrations and starts Gunicorn |
| `frontend/Dockerfile` | Multi-stage build, Angular on `node:20-alpine`, served by unprivileged nginx |
| `frontend/nginx.conf.template` | Serves the Angular app and forwards `/api`, `/admin` and `/static` to the backend |
| `docker-compose.yaml` | Services `frontend`, `backend` and `database` (PostgreSQL) with ports, volume and restart policy |
| `.github/workflows/deployment.yaml` | Builds, pushes and deploys the images |
| `.env.example` | Template for the `.env` file with all settings |

## Table of Contents

- [Quickstart](#quickstart)
  - [Manual start](#manual-start)
  - [Automated deployment](#automated-deployment)
- [Usage](#usage)
  - [Configuration](#configuration)
  - [Deployment workflow](#deployment-workflow)
  - [Operation](#operation)

## Quickstart

### Manual start

Prerequisites: Docker with the Compose plugin. Run on the server:

```bash
git clone https://github.com/your-github-username/conduit-container.git
cd conduit-container
cp .env.example .env    # fill in the empty values
docker compose up -d
```

The frontend is then available at `http://<server-ip>:8282`.

### Automated deployment

Prerequisites: a VM with Docker and the Compose plugin, and your fork of this repository on GitHub.

1. **On your computer**, create a key pair for the workflow (without passphrase, outside the repository):

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/conduit_deploy_key -N ""
   ssh-keyscan -t ed25519 <server-ip>    # output is used for SSH_KNOWN_HOSTS
   ```

2. **On the server**, add the content of `~/.ssh/conduit_deploy_key.pub` to `~/.ssh/authorized_keys`. Nothing else is needed there: the workflow creates the project folder and the `.env`.
3. **On GitHub**, open the repository and go to *Settings → Secrets and variables → Actions → New repository secret*. Add:

   | Secret | Value |
   |--------|-------|
   | `SSH_PRIVATE_KEY` | Content of `~/.ssh/conduit_deploy_key` |
   | `SSH_HOST` | IP address or hostname of the server, also used as `DJANGO_ALLOWED_HOSTS` |
   | `SSH_USER` | User on the server |
   | `SSH_KNOWN_HOSTS` | Output of the `ssh-keyscan` command |
   | `DJANGO_SECRET_KEY` | Long random string, e.g. from `openssl rand -base64 48` |
   | `POSTGRES_PASSWORD` | Password of the database |
   | `DJANGO_SUPERUSER_PASSWORD` | Password of the admin account |

   The host ports are optional repository variables on the *Variables* tab: `FRONTEND_HOST_PORT` (default `8282`) and `BACKEND_HOST_PORT` (default `8000`). Set them only if these ports are already used on the server.

4. Push to `main` or start the workflow by hand under *Actions → Deployment → Run workflow*. The workflow logs the server in to GHCR by itself, so the packages can stay private.

The frontend is then available at `http://<server-ip>:8282`.

## Usage

### Configuration

All values are set in `.env`, which is never committed. For a manual start it is created from `.env.example`; on the server the workflow writes it on every deployment from the secrets and variables above:

| Variable | Default | Purpose |
|----------|---------|---------|
| `DJANGO_SECRET_KEY` | – | Django secret key (required) |
| `POSTGRES_PASSWORD` | – | Database password (required) |
| `DJANGO_SUPERUSER_PASSWORD` | – | Password of the admin account |
| `DJANGO_ALLOWED_HOSTS` | `localhost` | Server IP or hostname, comma-separated |
| `FRONTEND_HOST_PORT` | `8282` | Host port of the frontend |
| `BACKEND_HOST_PORT` | `8000` | Host port of the backend, bound to localhost only |
| `BACKEND_IMAGE` | `conduit-backend` | Backend image, set by the workflow to `ghcr.io/<owner>/conduit-backend` |
| `FRONTEND_IMAGE` | `conduit-frontend` | Frontend image, set by the workflow to `ghcr.io/<owner>/conduit-frontend` |
| `IMAGE_TAG` | `latest` | Image tag, set by the workflow to the commit SHA |

Non-critical settings such as database name, user and internal ports are set in `docker-compose.yaml` under `environment`. Locally, apply a change with `docker compose up -d`, or `docker compose up -d --build` after a change to the Dockerfiles. For example, set `FRONTEND_HOST_PORT=9090` in `.env` and run `docker compose up -d` to serve the frontend on port 9090. On the server, change the secret or variable on GitHub instead and run the workflow again, because the next deployment overwrites the `.env`.

### Deployment workflow

The workflow runs on GitHub, so all steps below happen automatically on every push to `main` or `feature/conduit-deployment`:

1. **build** — builds both images and pushes them to GHCR, tagged with the commit SHA and `latest`. The image names are derived from the repository owner, so a fork pushes to its own registry.
2. **deploy** — writes the SSH key and the known host from the secrets, opens an SSH connection, creates the folder `~/conduit-container` if it does not exist, copies `docker-compose.yaml` to `~/conduit-container`, writes the `.env` there from the secrets and variables, logs the server in to GHCR with the short-lived workflow token and runs `docker compose pull` and `docker compose up -d --remove-orphans`. The server is logged out of GHCR again afterwards.

Every step stops on the first error (`set -e` on the server), so a failed command ends the workflow with an error and leaves the running containers untouched. If a required secret is missing, the workflow stops with a message that names it, before the `.env` is written. To deploy another branch, add it under `on.push.branches`; to use another folder on the server, change `~/conduit-container` in the deploy job.

To roll back, run on the server with the SHA of an earlier commit (for private packages, log in first with `docker login ghcr.io` and a personal access token with `read:packages`):

```bash
cd ~/conduit-container
IMAGE_TAG=<commit-sha> docker compose up -d
```

### Operation

All commands run on the server in the project folder.

**Start and stop** — manage the running stack:

```bash
docker compose stop       # stop the containers
docker compose restart    # restart the containers
docker compose down       # remove the containers, the data is kept
```

The containers use `restart: unless-stopped`, so they start again after a crash or a reboot.

**Admin panel** — create the admin account once and log in at `http://<server-ip>:8282/admin/` with the email and `DJANGO_SUPERUSER_PASSWORD`:

```bash
docker compose exec backend python manage.py createsuperuser --noinput --username admin --email admin@example.com
```

**Data** — the database is stored in the named volume `postgres-data` and survives restarts, rebuilds and deployments. `docker compose down -v` deletes it.

**Logs** — view or save the logs of a container:

```bash
docker compose logs -f backend
docker logs conduit-backend-1 > conduit-backend-logs.txt
```
