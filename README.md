# Go Blog Service

A small Go HTTP service with a static frontend and sample user endpoint, structured for future database-backed development.

## Requirements

Go and dependencies in go.mod.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/blog-service-go.git
cd blog-service-go
go mod download
go run ./cmd
```

## Features and usage

Open http://localhost:8080/ for the frontend; curl http://localhost:8080/users returns sample user JSON. Static assets are served under /static/.

## Project structure

cmd/main.go — server entry; pkg/handler/ — HTTP handlers; pkg/model/ — data models; internal/database/db.go — PostgreSQL connection helper; static/ — frontend.

## Limitations and development notes

The current entry point does not initialize PostgreSQL or register a posts API. The user handler returns hard-coded sample data. No authentication or production TLS is configured; restrict access to a development environment.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.
