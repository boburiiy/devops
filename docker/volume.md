```bash
# Create and manage a named volume.
docker volume create app-data
docker volume ls
docker volume inspect app-data

# Mount a named volume at /data.
docker run -d --name app -v app-data:/data alpine sleep infinity

# Bind-mount the current directory at /site.
docker run --rm -v "$PWD:/site" alpine ls /site

# Docker automatically removes bind-mounted changes because they live on the host.
docker volume rm app-data
```

For bind mounts, use a non-`/var/lib/docker` host path. On Docker Desktop, the host directory must be shared/configured with the Docker application.
