- `FROM`: Selects the base image.
- `WORKDIR`: Sets the working directory.
- `COPY` / `ADD`: Copies files into the image. Prefer `COPY` for simple file copies.
- `RUN`: Executes commands while building the image.
- `ENV`: Sets environment variables.
- `EXPOSE`: Documents the container's listening port.
- `CMD`: Defines the default command.
- `ENTRYPOINT`: Defines the executable for the container.
- `USER`: Runs subsequent instructions as a non-root user.
- `HEALTHCHECK`: Configures a health check.

Example:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```
