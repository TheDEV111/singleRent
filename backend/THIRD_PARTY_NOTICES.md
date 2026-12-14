# Third-Party Notices — SingleRent Backend

The SingleRent backend is licensed under the MIT License (see `../LICENSE`).
It depends on the following third-party open-source software, used under the
terms of their respective licenses. Full license texts are distributed with each
module (see the Go module cache or each project's repository).

| Module | Version | License |
|---|---|---|
| github.com/go-chi/chi/v5 | v5.0.12 | MIT |
| github.com/go-chi/cors | v1.2.1 | MIT |
| github.com/golang-jwt/jwt/v5 | v5.2.1 | MIT |
| github.com/google/uuid | v1.6.0 | BSD-3-Clause |
| github.com/lib/pq | v1.10.9 | MIT |
| github.com/joho/godotenv | v1.5.1 | MIT |

## Externally loaded assets

| Asset | Source | License |
|---|---|---|
| Swagger UI (`swagger-ui-dist@5`, loaded at runtime on `/swagger`) | https://github.com/swagger-api/swagger-ui | Apache-2.0 |

Swagger UI is not bundled in this repository; it is loaded from the unpkg CDN at runtime.
