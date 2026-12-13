# Docker

Docker packages applications and their dependencies into portable containers.

## Install Docker

For development machines, use Docker's official convenience script:

```bash
curl -fsSL https://get.docker.com | sudo sh

# Verify that Docker is working.
sudo docker run hello-world
```

Run Docker without `sudo`:

```bash
sudo usermod -aG docker "$USER"
newgrp docker
```

Verify the Docker and Compose versions:

```bash
docker version
docker compose version
```

## Core concepts

- **Image:** A read-only template used to create containers.
- **Container:** A running instance of an image.
- **Dockerfile:** Instructions for building an image.
- **Volume:** Persistent storage managed by Docker.
- **Network:** A private communication layer for containers.
- **Registry:** A service that stores and distributes images, such as Docker Hub.

## Working with images

```bash
# Search for and pull an image.
docker search nginx
docker pull nginx:latest

# List, inspect, and remove images.
docker images
docker image inspect nginx
docker rmi nginx:latest

# Remove unused images.
docker image prune
```

## Working with containers

```bash
# Run a container in the foreground.
docker run nginx

# Run an Nginx container in the background and publish port 8080.
docker run -d --name web -p 8080:80 nginx

# List running containers.
docker ps

# List all containers, including stopped ones.
docker ps -a

# View logs and follow new output.
docker logs web
docker logs -f web

# Open a shell inside a running container.
docker exec -it web /bin/bash

# Stop and restart a container.
docker stop web
docker start web

# Remove a stopped container.
docker rm web

# Remove a container and its anonymous volumes.
docker rm -v web

# Remove stopped containers, unused networks, dangling images, and build cache.
docker system prune
```

## Environment variables and commands

```bash
# Set an environment variable.
docker run --rm -e APP_ENV=production alpine env

# Override the default command.
docker run --rm alpine echo "Hello"

# Pass variables from a file.
docker run --env-file .env --rm alpine env
```

## Docker Swarm

Initialize a Swarm on the manager node:

```bash
docker swarm init
```

On each worker, run the join command printed by this command on the manager:

```bash
docker swarm join-token worker
```

The join token grants access to the Swarm; treat it as a secret. On the manager, list nodes and deploy a replicated service:

```bash
docker node ls

docker service create --name web --replicas 3 -p 8080:80 nginx:alpine
docker service ls
docker service ps web
docker service scale web=5
```

Deploy or remove a stack from a Compose file:

```bash
docker stack deploy --compose-file compose.yaml mystack
docker stack ls
docker stack rm mystack
```

Leave a Swarm from a worker with `docker swarm leave`. To remove the current manager, use `docker swarm leave --force` only when it is safe to do so.

## Create an image with a Dockerfile read [build.md](./build.md)

## Dockerfile instructions read [dockerfile.md](./dockerfile.md)

## Volumes and bind mounts read [volume.md](volume.md)

## Networks read [network.md](./network.md)

## Docker Compose read [compose.md](./compose.md)

## Copy data and files

```bash
# Copy from host to container.
docker cp ./config.json web:/app/config.json

# Copy from container to host.
docker cp web:/var/log/nginx/access.log ./access.log
```

## Resource limits

```bash
docker run -d --name worker \
  --memory="512m" \
  --cpus="1.0" \
  --pids-limit=256 \
  alpine sleep infinity
```

View resource usage:

```bash
docker stats
```

## Container troubleshooting

```bash
# Inspect configuration and networking.
docker inspect web

# View processes inside a container.
docker top web

# View container and host port mappings.
docker port web

# Follow container logs from the most recent lines.
docker logs --tail 100 -f web

# Start a temporary troubleshooting container on a network.
docker run --rm -it --network app-network alpine /bin/sh
```

Check exit status and startup failures:

```bash
docker ps -a
docker inspect --format '{{.State.ExitCode}}' web
docker logs web
```

## Publish an image

```bash
# Log in to Docker Hub or another registry.
docker login

# Tag the local image for a registry.
docker tag hello-docker:1.0 USERNAME/hello-docker:1.0

# Push the image.
docker push USERNAME/hello-docker:1.0

# Pull it on another machine.
docker pull USERNAME/hello-docker:1.0
```

Replace `USERNAME` with your registry username or organization name.

## Security and build best practices

- Use minimal, pinned base images rather than `latest`.
- Run containers as a non-root user.
- Don't bake secrets or credentials into images or environment files.
- Scan images regularly:

  ```bash
  docker scout cves my-image:1.0
  ```

- Use `.dockerignore` to exclude secrets and unnecessary files.
- Prefer `COPY` over `ADD`.
- Keep one concern per container.
- Use health checks and graceful shutdown handling.
- Update base images and application dependencies regularly.
- Use read-only containers and filesystems where possible:

  ```bash
  docker run --read-only --tmpfs /tmp nginx:alpine
  ```

- Use secret management for production workloads instead of plain environment variables.

Example `.dockerignore`:

```text
.git
.env
node_modules
*.log
Dockerfile*
compose*.yaml
```

## Cleanup

```bash
# Remove all stopped containers.
docker container prune

# Remove all unused networks.
docker network prune

# Remove unused and dangling images.
docker image prune -a

# Remove unused volumes (only after confirming they are no longer needed).
docker volume prune

# Remove stopped containers, unused networks, images, and build cache.
docker system prune -a
```
