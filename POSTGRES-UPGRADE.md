# Upgrade PostgreSQL 14 to 16

FlowFuse 3.4.0 ships PostgreSQL 16 in the Docker Compose install. If you are upgrading from 3.3.x or earlier, upgrade the database first. PostgreSQL 16 refuses to start against a version 14 data directory, so FlowFuse stays down until the data is migrated.

This guide takes you through the backup, the database upgrade, and the usual FlowFuse upgrade in one pass. FlowFuse is offline from step 2 until the end.

## Before you start

- **You use the bundled PostgreSQL container.** If FlowFuse points at an externally hosted database, upgrade that database through your provider instead, then follow the [standard upgrade instructions](https://flowfuse.com/docs/install/docker/#upgrade).
- **You have not changed `POSTGRES_USER` or `POSTGRES_PASSWORD`** on the `postgres` service in `docker-compose.yml`. If you have, use your own values in the commands below.
- **Your Compose project is named `flowfuse`.** That gives the container name `flowfuse-postgres-1` and the volume name `flowfuse_db`, both of which appear throughout this guide. Run `docker compose ls` to check your project name and substitute it if it differs.

## 1. Back up the database

FlowFuse uses two databases: `flowforge` for the platform, and `ff-context` for Node-RED persistent context. Back up both while the containers are still running.

```bash
docker exec -i flowfuse-postgres-1 pg_dump -U root -d flowforge | bzip2 > flowforge-backup.sql.bz2
docker exec -i flowfuse-postgres-1 pg_dump -U root -d ff-context | bzip2 > ff-context-backup.sql.bz2
```

If either command shows an error, fix it and run the backup again before you move on. The containers have to be running for the backup to work, and step 2 stops them.

Keep a copy of your current Compose file as well:

```bash
cp docker-compose.yml docker-compose-backup.yml
```

## 2. Stop FlowFuse

```bash
docker compose -p flowfuse down --rmi all
```


## 3. Upgrade the database

```bash
docker run --rm -it --name pgupdate \
  -v flowfuse_db:/var/lib/postgresql/data \
  -e POSTGRES_USER=root \
  -e POSTGRES_PASSWORD=secret \
  -e PGAUTO_ONESHOT=yes \
  pgautoupgrade/pgautoupgrade:16-trixie
```

The container upgrades the data directory to version 16 and exits. If it exits with an error, don't start FlowFuse. Download the new Compose file before moving to [Restore backup to PostgreSQL 16](#restore-sql-backup-to-postgresql-16).

## 4. Upgrade FlowFuse

From here on this is the [standard upgrade](https://flowfuse.com/docs/install/docker/#upgrade).

1. Download the latest Compose file:
    ```bash
    curl -L -o docker-compose.yml https://github.com/FlowFuse/docker-compose/releases/latest/download/docker-compose.yml
    ```
2. Check that your `.env` file is still in place and holds your installation's configuration. Download an example if you need one:
    ```bash
    curl -o .env.example https://raw.githubusercontent.com/FlowFuse/docker-compose/refs/heads/main/.env.example
    ```
3. Pull the latest default stack container, and any other stacks you have configured:
    ```bash
    docker pull flowfuse/node-red:latest
    ```
4. Start the project. With automatic TLS:
    ```bash
    docker compose --profile autotls -p flowfuse up -d
    ```
    In every other case:
    ```bash
    docker compose -p flowfuse up -d
    ```

## 5. Check the upgrade worked

```bash
docker exec -i flowfuse-postgres-1 psql -U root -tAc 'show server_version'
```

The command reports a version starting with `16`. Open FlowFuse and confirm your instances, devices and team settings are all there.

**If everything looks right, your upgrade is complete. Stop here.** You don't need to restore the backups you made in step 1, but keep them somewhere safe.

---

## Restore SQL backup to PostgreSQL 16

> [!WARNING]
> Skip this section if your upgrade worked. These steps permanently delete your current database and rebuild it from your backups.

Use these steps if [Upgrade the database](#3-upgrade-the-database) exited with an error, or if data was missing when you [checked the upgrade](#5-check-the-upgrade-worked). You need both backup files from [Back up the database](#1-back-up-the-database), so don't continue without them.

If you're unsure whether to restore, or you hit an error you can't resolve, [open a support ticket](https://flowfuse.com/support/) titled "Help upgrading Postgres". Include the step you were on and the full error message.

1. Stop the containers:
    ```bash
    docker compose -p flowfuse down
    ```
2. Delete the database volume:
    ```bash
    docker volume rm flowfuse_db
    ```
3. Bring up PostgreSQL on its own. It creates the `forge` user and both empty databases:
    ```bash
    docker compose -p flowfuse up -d --wait postgres
    ```
4. Load the dumps:
    ```bash
    bzcat flowforge-backup.sql.bz2 | docker exec -i flowfuse-postgres-1 psql -U root -d flowforge
    bzcat ff-context-backup.sql.bz2 | docker exec -i flowfuse-postgres-1 psql -U root -d ff-context
    ```
5. Start the rest of the stack with automatic TLS:
    ```bash
    docker compose --profile autotls -p flowfuse up -d
    ```
    In every other case:
    ```bash
    docker compose -p flowfuse up -d
    ```
    
When FlowFuse is back up, repeat the checks in [Check the upgrade worked](#5-check-the-upgrade-worked) to confirm the restore worked.
