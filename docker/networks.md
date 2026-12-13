```bash
# Create a bridge network.
docker network create app-network

# Attach containers to the network.
docker run -d --name database --network app-network postgres:16

docker run -d --name api --network app-network \
  -e DATABASE_URL=postgresql://postgres:secret@database:5432/postgres \
  -p 3000:3000 my-api

# Containers on the same network use container names for DNS.
docker network inspect app-network
docker network rm app-network
```