# College Dashboard – Docker 3-tier deployment

## Architecture
- Tier 1: React/Vite frontend served by Nginx (host port 80)
- Tier 2: FastAPI backend (internal container port 8000)
- Tier 3: MySQL 8.0 database (internal container port 3306)
- Docker Compose creates the private network and persistent MySQL volume.

## Requirements
Install Docker Desktop and ensure the Docker Engine is running.

## Start
1. Open a terminal in this project directory.
2. Copy `.env.example` to `.env` and change the passwords/secrets.
3. Run: `docker compose up -d --build`
4. Check: `docker compose ps`
5. Open: http://localhost
6. API docs: http://localhost/docs

## API docs note
The frontend Nginx proxy forwards `/api/...` to the backend. For direct API
documentation while learning, run `docker compose port backend 8000` will not
work because the backend is intentionally internal-only. Temporarily add
`ports: ["8000:8000"]` under the backend service, then recreate the stack.
Open http://localhost:8000/docs.

## Useful commands
- `docker compose logs -f` — follow all logs
- `docker compose logs -f backend` — backend logs
- `docker compose ps` — container status
- `docker compose restart backend` — restart API
- `docker compose down` — stop and remove containers/network
- `docker compose down -v` — ALSO delete database volume/data (destructive)

MySQL data persists in the `mysql_data` volume when using `docker compose down`.
The SQL initialization script runs only when the MySQL data directory is empty.
Do not use `down -v` unless you intentionally want to erase the database.

## Important
- Never commit `.env` or real credentials to Git.
- Change the sample database password and SECRET_KEY before deployment.
- The sample SQL seeds default admin/exam accounts; change default passwords
  before using this system with real student data.
