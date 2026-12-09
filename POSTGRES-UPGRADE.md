# PostgreSQL v14 to v16 Upgrade

As part of the FlowFuse v3.34.0 release the PostgreSQL version shipped with the Docker Compose install method has been upgraded to v16.

These instructions will guide you through the process of upgrading both FlowFuse and the PostgreSQL instance

## Assumptions

- Docker Compose commands include the `-p flowfuse` option to set the project name. Your project name can be found by running `docker compose ls`
- The posgres service in the `docker-compose.yml` has not_ been edited (specifically the `POSTGRES_PASSWORD` and `POSTGRES_USER` environment variables)
- You are using the bundled PostgreSQL database and not an externally hosted version.

## Backup

Before starting any migration it is important to ensure a full backup of the database is performed.

The following commands will write a compressed database backup to a file called flowfuse-db-backp-sql.bz2 in the current directory.

```bash
docker exec -it flowfuse-postgres-1 pg_dump flowforge | bzip2 > flowfuse-db-backup-sql.bz2 
```

You should also take a copy of your current `docker-compose.yml` file

```bash
cp docker-compose.yml docker-compose-backup.yml
```

## Upgrade

Once the backup has completed the following steps need to be completed to upgrade FlowFuse and the PostgreSQL instance. These instructions insert part 2 into the [normal upgrade instructions](https://flowfuse.com/docs/install/docker/#upgrade)

1. Stop the docker compose project
    ```bash
    docker compose -p flowfuse down --rmi all
    ```
2. Run the in place database upgrade
    ```bash
    docker run --rm -it --name pgupdate -v flowfuse_db:/var/lib/postgresql/data -e POSTGRES_PASSWORD=password -e POSTGRES_USER=root -e PGAUTO_ONESHOT=yes pgautoupgrade/pgautoupgrade:16-trixie
    ```
3. Download the latest Docker Compose files
    ```bash
    curl -L -o docker-compose.yml https://github.com/FlowFuse/docker-compose/releases/latest/download/docker-compose.yml
    ```
4. Make sure the `.env` file is present and contains your installation-specific configuration. Download an example `.env` file if needed:
    ```bash
    curl -o .env.example https://raw.githubusercontent.com/FlowFuse/docker-compose/refs/heads/main/.env.example
    ```
5. Pull the latest version of the default stack container (and any other stacks you have configured)
   ```bash
   docker pull flowfuse/node-red:latest
   ```
6. Start the project depending on the TLS configuration:
    - automatic TLS:
        ```bash
        docker compose --profile autossl -p flowfuse up -d
        ```
    - any other scenario:
        ```bash
        docker compose -p flowfuse up -d
        ```

## Restore from Backup

Should there be a problem the following instructions can be used to populate the PostgreSQL v16 databse from the backup.

1. Stop any running containers
    ```bash
    docker compose -p flowfuse down --rmi all
    ```
2. Delete PostgreSQL v16 database volume
   ```bash
   docker volume rm flowfuse_db
   ```
3. Bring up the containers but do not start them
    - automatic TLS:
        ```bash
        docker compose --profile autossl -p flowfuse up -d --no-start
        ```
    - any other scenario:
        ```bash
        docker compose -p flowfuse up -d --no-start
        ```
4. Manually start the PostgreSQL container
   ```bash
   docker start flowfuse-postgres-1
   ```
5. Restore the backup
   ```bash
   bzcat flowfuse-db-backup-sql.bz2 | docker exec -it flowfuse-postgres-1 pg_restore -c flowforge
   ```
6. Restart other containers
   ```bash
   docker compose -p flowfuse start