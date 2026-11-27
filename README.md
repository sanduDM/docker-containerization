# Docker & Containerization Module

A simple Node.js web app connected to a PostgreSQL database, containerized with Docker and run using Docker Compose.

Flow: Source Code → Dockerfile → Image → Container → Docker Compose → Running App

## Tools Used
- Node.js (Express)
- PostgreSQL
- Docker and Docker Compose

## Containers vs Virtual Machines
- A virtual machine runs a full operating system, so it is big and slow to start.
- A container shares the host's OS kernel, so it is small and starts in seconds.

## How Docker Works
- **Docker client:** the CLI used to type commands
- **Docker daemon:** builds images and runs containers
- **Docker Hub:** where images are stored and downloaded from
- **Image:** a template used to create containers
- **Container:** a running copy of an image

## Project Files
```
app/
  server.js
  package.json
Dockerfile
.dockerignore
docker-compose.yml
.env.example
README.md
```

## How to Run
1. Clone the repo and open the folder:
```bash
git clone https://github.com/sanduDM/docker-containerization-module.git
cd docker-containerization-module
```
2. Create the `.env` file:
```bash
copy .env.example .env
```
(Use `cp` instead of `copy` on Mac/Linux.)

3. Open `.env` and set a password.

4. Start everything:
```bash
docker compose up -d --build
```
5. Open in the browser:
- http://localhost:3000
- http://localhost:3000/health (shows OK when the database is connected)

6. Stop everything:
```bash
docker compose down
```

## Steps

### 1. Install Docker
Install Docker Desktop and test it:
```bash
docker --version
docker compose version
docker run hello-world
```

### 2. Build an image
Write a Dockerfile using `node:20-alpine`, then build it:
```bash
docker build -t docker-demo:1.0 .
docker images
```

### 3. Run a container
```bash
docker run -d --name demo-app -p 3000:3000 docker-demo:1.0
```

### 4. Docker commands
| Command | Purpose |
|---|---|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker logs demo-app` | View logs |
| `docker exec -it demo-app sh` | Open a shell inside the container |
| `docker stop demo-app` | Stop a container |
| `docker start demo-app` | Start a container |
| `docker rm -f demo-app` | Remove a container |
| `docker inspect demo-app` | Show container details |

### 5. Networking, volumes and environment variables
- Create a custom network so containers can reach each other by name.
- Create a volume so database data is not lost.
- Pass the database username and password with environment variables.

```bash
docker network create app-net
docker volume create pgdata
docker run -d --name db --network app-net -e POSTGRES_USER=appuser -e POSTGRES_PASSWORD=secret123 -e POSTGRES_DB=appdb -v pgdata:/var/lib/postgresql/data postgres:16-alpine
docker run -d --name demo-app --network app-net -p 3000:3000 -e DB_HOST=db -e DB_USER=appuser -e DB_PASSWORD=secret123 -e DB_NAME=appdb docker-demo:1.0
```

To test the volume: add a row to the database, remove the database container, start a new one with the same volume, and check that the row is still there.

### 6. Docker Compose
Put the app, database, network and volume in one `docker-compose.yml` file and start everything with one command:
```bash
docker compose up -d --build
docker compose ps
docker compose logs app
docker compose down
```
`docker compose down` keeps the data. `docker compose down -v` deletes it.

### 7. Optimize the Dockerfile
- Use `node:20-alpine` (about 212 MB) instead of `node:20` (about 1 GB).
- Copy `package.json` before the source code so Docker can reuse the cached `npm install` step.
- Add a `.dockerignore` file.
- Run the app as a non-root user.

After changing one line in `server.js` and rebuilding, the `npm install` step is cached, so the build is much faster.

## Key Points
- Containers are much lighter than virtual machines.
- `docker compose down` keeps data, but `docker compose down -v` deletes it.
- The order of lines in a Dockerfile affects build speed.
- Passwords belong in a `.env` file, not in the code or on GitHub.
