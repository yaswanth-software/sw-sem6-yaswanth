# Campus Events API

A small API that lists upcoming campus events. It is the **reference app** for the Sprint 1 DevOps LUs. You will containerise, automate, monitor and recover this same app over the next two weeks of LUs.

## What it does

| Endpoint | What it returns | Touches the database? |
| --- | --- | --- |
| `GET /health` | `{"status":"ok"}` if the Node process is running | No |
| `GET /ready` | `{"status":"ready"}` if the app can reach PostgreSQL, else `503` | Yes |
| `GET /api/events` | The list of upcoming events | Yes |

## Tech stack

- Node.js 18 or later (plain `http` module, no framework)
- PostgreSQL 14 or later
- [`pg`](https://node-postgres.com/) as the database driver

## How a request flows

```text
Browser / curl
     |
     |  HTTP on port 3000
     v
Node.js app  (src/server.js -> src/routes.js)
     |
     |  SQL over TCP on port 5432  (src/db.js, settings from src/config.js)
     v
PostgreSQL  (database "events", table "events")
```

## Prerequisites

- Node.js 18 or later: `node -v`
- PostgreSQL running locally on port 5432, **or** Docker to start one with a single command (Option B below)

## Setup

```bash
git clone <your-copy-of-this-repo>
cd sw-sem6-campus-events
npm install
cp .env.example .env    # then set DB_PASSWORD
```

### Start PostgreSQL

**Option A: local PostgreSQL**

```bash
createuser events --pwprompt     # use the same password as in .env
createdb events --owner events
```

**Option B: Docker (you learn this properly in LU 2.5)**

```bash
docker run -d --name events-db \
  -e POSTGRES_USER=events -e POSTGRES_PASSWORD=events -e POSTGRES_DB=events \
  -p 5432:5432 postgres:16-alpine
```

### Load sample data and run

```bash
set -a; source .env; set +a     # load .env into this shell
npm run db:seed                 # Seeded 4 events.
npm start                       # Campus Events API listening on http://localhost:3000
```

### Check it works

```bash
curl localhost:3000/health       # {"status":"ok"}
curl localhost:3000/ready        # {"status":"ready","database":"up"}
curl localhost:3000/api/events   # 4 events
npm test                         # 1 passing test
```

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | Port the app listens on |
| `DB_HOST` | `localhost` | PostgreSQL host |
| `DB_PORT` | `5432` | PostgreSQL port |
| `DB_USER` | `events` | Database user |
| `DB_PASSWORD` | (none) | Database password. Never commit it. |
| `DB_NAME` | `events` | Database name |

## Logs

Every request prints one line:

```text
2027-01-10T09:15:02.118Z GET /api/events 200 12ms
```

If the database is down, you see:

```text
ERROR /api/events: ECONNREFUSED
2027-01-10T09:15:09.004Z GET /api/events 503 3ms
```

## Project layout

```text
src/server.js     starts the HTTP server
src/routes.js     the three endpoints and the request log
src/db.js         PostgreSQL connection pool
src/config.js     reads settings from environment variables
src/seed.js       loads db/seed.sql
db/seed.sql       table and sample data
tests/            node:test tests, run with npm test
docs/baseline.md  how the app behaves today, before the DevOps LUs
```
