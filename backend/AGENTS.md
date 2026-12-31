# AGENTS.md — Backend

Guidance for AI coding agents working in `backend/` of the Money Tracker project.

## Overview

A Go REST API for a personal money tracker, built with Gin, GORM and PostgreSQL. It serves the
Next.js frontend (`../frontend`). The frontend calls this API only from its server-side API routes,
forwarding the user's JWT as `Authorization: Bearer <token>`. Every route is prefixed with
`/backend-api`, and the server listens on `:8080`.

## Tech stack

| Area | Library |
| --- | --- |
| Language | Go 1.25 (module name `money-tracker`) |
| HTTP framework | `github.com/gin-gonic/gin` v1.11 |
| Validation | `github.com/go-playground/validator/v10`, through Gin `binding:"..."` tags |
| ORM / DB | `gorm.io/gorm` + `gorm.io/driver/postgres` (`pgx/v5` underneath) |
| Auth | `github.com/golang-jwt/jwt/v5` (HS256), `golang.org/x/crypto` (password hashing) |
| IDs | `github.com/google/uuid` (UUID primary keys, DB default `gen_random_uuid()`) |
| Config | `github.com/joho/godotenv` loads `../.env` (the repo root) |

## Commands

```bash
go run .              # run locally; needs Postgres plus the env vars below
go build ./...        # compile check
go vet ./...          # static checks
gofmt -w .            # format; always run before finishing
go mod tidy           # after adding or removing imports
docker build -t money-tracker-backend .
```

There are no tests yet. If you add some, put them next to the code as `*_test.go` and run `go test ./...`.

## Environment variables

These are read from the process environment, or from `../.env` when you run from `backend/`:

- `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` — database connection (`sslmode=disable`)
- `JWT_SECRET` — key used to sign and verify JWTs
- `GIN_MODE` — leave empty for debug mode; any value switches to release mode

Never commit `.env` or print its values.

## Project structure

```
main.go                       # loads .env, InitDB, RunMigrations (AutoMigrate), CORS middleware, routes, r.Run(":8080")
internal/
  config/config.go            # AppConfig struct (mostly unused; db reads os.Getenv directly)
  db/services.go              # package dbmodels: global `DB *gorm.DB`, InitDB, RunMigrations
  models/                     # GORM models: User, Account, Category, Transaction
  schemas/                    # Request/response DTOs with json/form/binding tags
  routes/routes.go            # all route registration (public + JWT-protected group)
  middleware/auth.go          # JWTAuthMiddleware (Bearer token -> services.VerifyToken)
  controllers/                # Gin handlers: parse/validate input, call service, write JSON
  services/                   # business logic + DB queries using dbmodels.DB
```

## Architecture & conventions

A request passes through these layers: **routes → middleware → controllers → services → `dbmodels.DB`**.

- **Routes** (`internal/routes/routes.go`)
  - Register every endpoint here.
  - Public endpoints (login, health) go on `router`. Everything else goes inside the `protected` group, which uses `JWTAuthMiddleware()`.
  - Paths are lowercase and unhyphenated (`/dashboard/rangedatespend`).
  - Register static paths such as `/transaction/search` before `/:id` paths when they could clash.
- **Controllers** (`internal/controllers/<domain>_controller.go`)
  - Handler signature is `func(c *gin.Context)`, exported, and named for the action (`GetAllTransaction`, `InsertTransaction`).
  - Bind input with `c.ShouldBindQuery` (GET) or `c.ShouldBindJSON` (POST) into a `schemas` struct. On a bind error, return 400 with `gin.H{"error": err.Error()}`.
  - Dates come in as **RFC3339** strings (`time.Parse(time.RFC3339, ...)`). Check that `date_to` is not before `date_from`.
  - Pagination uses the `take` (default 10) and `offset` (default 0) query params.
  - Every `c.JSON` on an error path must be followed by a `return`.
  - Map `gorm.ErrRecordNotFound` (checked with `errors.Is`) to 404.
- **Response shapes** — the frontend depends on these, so keep them stable:
  - Paginated lists return `{ "data": [...], "pagination": { "page", "page_size", "total", "total_pages" } }`. This matches `ResponseGet<T>` in the frontend.
  - Single values return `{ "data": ... }`.
  - Errors return `{ "error": "..." }`. Some older handlers use `"message"`; use `"error"` in new code.
  - JSON field names are `snake_case`.
- **Services** (`internal/services/<domain>_service.go`)
  - Plain exported functions that take a schema or primitive arguments and return `(result, error)`.
  - Use the global `dbmodels.DB` for queries.
  - Use the GORM query builder for simple queries and `Preload` for relations (`Account`, `Account.User`, `Category`).
  - Use `DB.Raw(query, args...).Scan(&dst)` for aggregations or CTEs (PostgreSQL-specific SQL such as `generate_series` and `::date` is fine).
  - Always pass user values as `?` placeholders and never build SQL with `fmt.Sprintf`.
  - Define result structs for scans in the service file, with json tags. Use pointer fields (`*float64`) for nullable columns.
- **Models** (`internal/models/`)
  - UUID primary keys with `gorm:"type:uuid;primaryKey;default:gen_random_uuid()"`.
  - Money is stored as `decimal(10,2)` and mapped to `float64`.
  - Optional columns are pointers.
  - Timestamps use `autoCreateTime` / `autoUpdateTime`.
  - `Transaction.Type` is constrained to `'income' | 'expense'`.
- **Schemas** (`internal/schemas/`)
  - DTOs carry `json`, `form` (for query binding) and `binding:"required"` tags. Name them `<Action><Thing>DTO`.

Adding a new model: create it in `internal/models/`, then add it to `db.AutoMigrate(...)` in
`internal/db/services.go`, ordered so foreign key dependencies come first. There is no
migration tool; schema changes rely on GORM AutoMigrate.

Adding an endpoint usually needs a matching proxy route in
`../frontend/app/api/...` and a fetcher in `../frontend/lib/queries/...`. See
`../frontend/AGENTS.md`.

## Known pitfalls

- `services/auth_service.go` reads `JWT_SECRET` into a package-level variable, which happens **before**
  `godotenv.Load` runs in `main`. If the secret only exists in `.env`, it is empty at runtime. Read it lazily
  (inside the function) or set it in the real environment.
- CORS in `main.go` allows only `http://localhost:3000` (marked TODO).
- In `go.mod`, every dependency is marked `// indirect`. Running `go mod tidy` fixes this.
- `VerifyToken` checks the signature and expiry but does not put the claims (username) on the Gin context.
  Queries are not currently scoped per user.
- Errors are logged with `fmt.Println`. Don't leak raw DB errors to clients in new code.

## Deployment

The `Dockerfile` does a multi-stage build (`golang:1.25-alpine` → `alpine`, with a static `CGO_ENABLED=0` binary),
runs as a non-root user and exposes port 8080. Postgres runs through `../docker-compose.yaml`. The `../k8s/`
manifests and `../.github/workflows/docker-build.yaml` build the images. If you add a new environment variable,
update those too.

## Commits

Conventional commits scoped to the area, e.g. `feat(backend): ...`, `fix(backend): ...`.
