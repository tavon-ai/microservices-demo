# Docker Compose

This repository includes a local-only Docker Compose setup for running the core Online Boutique demo without Kubernetes, Skaffold, Kustomize, Istio, or Google Cloud integrations.

## Start the app

From the repository root:

```sh
docker compose up --build
```

Open the frontend:

```sh
open http://localhost:8080
```

Only the frontend is published to the host by default. The other services are available only on the Compose network by their service names, for example `productcatalogservice:3550` and `cartservice:7070`.

## Stop the app

```sh
docker compose down
```

To also remove the Redis cart data volume and reset all carts:

```sh
docker compose down -v
```

## Logs

Follow all logs:

```sh
docker compose logs -f
```

Follow a single service, such as the frontend:

```sh
docker compose logs -f frontend
```

## Optional load generator

The load generator is behind the `loadgen` profile and does not run by default:

```sh
docker compose --profile loadgen up --build
```

By default it targets `frontend:8080` with `USERS=10` and `RATE=1`. Override these values from the command line if needed:

```sh
USERS=50 RATE=5 docker compose --profile loadgen up --build
```

## Platform support

Docker Compose builds for your local platform by default. On Intel/AMD machines this is typically `linux/amd64`; on Apple Silicon and ARM Linux this is typically `linux/arm64`.

To force a specific platform, set `DOCKER_DEFAULT_PLATFORM`:

```sh
DOCKER_DEFAULT_PLATFORM=linux/amd64 docker compose up --build
DOCKER_DEFAULT_PLATFORM=linux/arm64 docker compose up --build
```

For publishing multi-architecture images, use Docker Buildx with the service Dockerfiles, for example:

```sh
docker buildx build --platform linux/amd64,linux/arm64 ./src/frontend
```

## Data persistence

The `redis-cart` service uses a named Docker volume (`redis-cart-data`) so carts can survive container restarts. Use `docker compose down -v` for a clean reset.

## Limitations

This Compose setup is intended for local development and demos only. It does not provide:

- Kubernetes feature parity
- Istio or service mesh support
- Kustomize overlays
- Google Cloud tracing, profiling, or operations integrations
- Spanner or AlloyDB cart backends
- Shopping assistant/Gemini support by default
