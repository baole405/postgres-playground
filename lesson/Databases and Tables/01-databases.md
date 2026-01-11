# Databases in Postgres

## Connecting via Docker

Run the following command to connect to a running container named `pg`:

```bash
docker exec -u postgres -it pg psql
```

## Essential `psql` Commands

All `psql` commands begin with a backslash `\`.

- `\?`: Help list
- `\l`: List all databases
- `\c [database_name]`: Connect to a specific database
- `\d`: Show tables and sequences in the current database

## Default Databases

- `template1`: The default template used when creating a new database.
- `template0`: A clean backup; never modify it. Recreate `template1` from here if needed.
- `postgres`: The default database for initial connections.

## Managing Databases

### Create a Database

```sql
CREATE DATABASE recipeguru;
```

### Philosophy

- Keep app-specific tables in one database.
- Separate databases for different "clients" (e.g., app data vs. analytics) to allow independent scaling.
