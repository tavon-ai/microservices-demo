# Online Boutique Workshop

A reduced, local-first version of Google's Online Boutique microservices demo.

This repo is intended for a workshop using Docker Compose.

## Services

Included:

- `frontend` — web UI at <http://localhost:8080>
- `productcatalogservice` — product data
- `cartservice` — cart API
- `redis-cart` — cart storage
- `currencyservice` — currency conversion
- `checkoutservice` — checkout flow
- `paymentservice` — mock payments
- `shippingservice` — mock shipping
- `emailservice` — mock confirmation emails

Removed from the original demo:

- `adservice`
- `recommendationservice`
- `loadgenerator`
- `shoppingassistantservice`

## Service dependencies

```mermaid
flowchart LR
    user[Browser] --> frontend

    frontend --> productcatalogservice
    frontend --> currencyservice
    frontend --> cartservice
    frontend --> shippingservice
    frontend --> checkoutservice

    cartservice --> redis[redis-cart]

    checkoutservice --> productcatalogservice
    checkoutservice --> cartservice
    checkoutservice --> currencyservice
    checkoutservice --> shippingservice
    checkoutservice --> paymentservice
    checkoutservice --> emailservice
```

## Run locally

```sh
docker compose up --build
```

Open:

```text
http://localhost:8080
```

## Stop

```sh
docker compose down
```

For a fully clean restart, including cart data:

```sh
docker compose down -v --remove-orphans
```

Then run the app again.

## Development

Service code lives in `src/`.

After changing code, rebuild with:

```sh
docker compose up --build
```

Useful checks:

```sh
docker compose ps
docker compose logs -f
```

Frontend tests:

```sh
cd src/frontend
go test ./...
```

## Notes

This version is intentionally smaller than the upstream demo and is focused on local development/workshop use, not production deployment.

## License

Based on GoogleCloudPlatform/microservices-demo. Apache 2.0 license.
