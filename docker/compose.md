Create [`compose.yml`](examples/compose/compose.yml):


```bash
# Start the services in the foreground.
docker compose up

# Start in the background.
docker compose up -d

# Display service status.
docker compose ps

# Follow service logs.
docker compose logs -f

# Execute a command in a service container.
docker compose exec web /bin/sh

# Stop containers without removing volumes.
docker compose stop

# Stop and remove containers and networks.
docker compose down

# Also remove named volumes.
docker compose down -v
```
