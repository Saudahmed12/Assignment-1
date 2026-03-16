# Deployment Improvements

## Changes Made

### 1. Removed Hardcoded Credentials
**Before:** Database credentials were hardcoded directly in `docker-compose.yml` and `backend/config/db.js`.

**After:** All sensitive values are now read from environment variables. A `.env` file is used locally and must never be committed to Git.

To run the app, create a `.env` file in the repo root:
```
DB_USER=admin
DB_PASSWORD=admin123
DB_NAME=orderdb
ALLOWED_ORIGIN=http://localhost:3000
```

Then run as normal:
```
docker compose up --build
```

### 2. Added Database Healthcheck
**Before:** The backend used `depends_on: db` which only waited for the Postgres container to start, not for it to be ready. This caused the backend to crash on a fresh `docker compose up`.

**After:** Added a `healthcheck` to the `db` service and changed the backend to use `condition: service_healthy`. The backend now only starts once Postgres is fully ready to accept connections.

### 3. Added `restart: unless-stopped`
**Before:** If any service crashed it would stay down until manually restarted.

**After:** All services will automatically restart if they crash unexpectedly, improving reliability in production.

### 4. Added `.env` to `.gitignore`
The `.env` file containing real credentials is excluded from Git to prevent accidental secret exposure.

## Files Changed
- `docker-compose.yml`
- `backend/config/db.js`
- `.gitignore`