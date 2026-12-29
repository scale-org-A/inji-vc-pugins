# Debug Notes

## `mimoto-service` exits with `FATAL: database "inji_mimoto" does not exist`

### Symptom

After a `docker compose down -v` followed by `docker compose up -d`, the `mimoto-service` container exits shortly after starting:

```bash
docker ps -a | grep mimoto
# mimoto-service   injistack/mimoto:0.21.0   Exited (1) ...
```

Its logs show:

```
HikariPool-1 - Exception during pool initialization.
org.postgresql.util.PSQLException: FATAL: database "inji_mimoto" does not exist
```

### Root Cause

The `database` service mounts three init scripts that Postgres only runs automatically the **first time** its data directory is initialized:

```yaml
volumes:
  - ./certify_init.sql:/docker-entrypoint-initdb.d/certify_init.sql
  - ./mimoto_init.sql:/docker-entrypoint-initdb.d/mimoto_init.sql
  - ./verify_init.sql:/docker-entrypoint-initdb.d/verify_init.sql
```

If the `database` container's data directory is left in an inconsistent state — for example, it gets killed or interrupted partway through running the init scripts (an unclean shutdown, host sleep/resume, `docker compose down` without `-v` at the wrong moment, etc.) — Postgres will still see an existing (non-empty) data directory on the next boot. In that case it logs:

```
PostgreSQL Database directory appears to contain a database; Skipping initialization
```

and skips `/docker-entrypoint-initdb.d/*.sql` entirely, even though the interrupted run never got as far as creating `inji_mimoto`. From then on, every restart just starts the already-broken data directory as-is — the init scripts never get a chance to run again.

You can confirm this by checking the `database` container's logs for that "Skipping initialization" line followed by the `FATAL: database "..." does not exist` errors from services that need the missing database.

### Fix

First, confirm which databases actually exist inside the running `database` container:

```bash
docker exec -it docker-compose-injistack-database-1 psql -U postgres -c '\l'
```

If `inji_mimoto` (or another expected database, e.g. `inji_verify`) is missing, run its init script manually against the already-running container. This is less destructive than `docker compose down -v`, since it won't wipe data from databases that *did* initialize correctly (e.g. `inji_certify`):

```bash
docker exec -i docker-compose-injistack-database-1 psql -U postgres < ./mimoto_init.sql
```

Then restart the affected service so it reconnects:

```bash
docker compose up -d mimoto-service
```

### Alternative (full reset)

If you'd rather not risk any partially-initialized state, wipe everything and let all init scripts run fresh:

```bash
docker compose down -v
docker compose up -d
```

This resets `inji_certify`, `inji_mimoto`, and `inji_verify` data together.
