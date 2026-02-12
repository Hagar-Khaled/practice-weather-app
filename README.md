# Weather App (UI + Auth + Weather)

Multi-service demo app with:
- UI (Node/Express)
- Auth service (Go + MySQL)
- Weather service (Python/Flask)

## Prerequisites
- Docker Desktop (with Compose)

## Quick start
From the project root:

```sh
docker compose build
docker compose up
```

UI will be available at http://localhost:3000.

## Environment variables
The compose file uses the following variables:
- `DB_PASSWORD` (default: `rootpass`)
- `APIKEY` (RapidAPI key for the weather service)

You can set them in your shell or a `.env` file in the project root:

```env
DB_PASSWORD=your_db_password
APIKEY=your_rapidapi_key
```

## Services and ports
- UI: 3000
- Auth: 8080
- Weather: 5000
- MySQL: 3306

## Notes
- Auth waits for MySQL healthcheck before starting.
- Weather service uses Flask + Werkzeug pinned for compatibility.
