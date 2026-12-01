# FlowFuse Docker Compose

An example Docker Compose project to run FlowFuse

## Prerequisites

### Docker Compose

FlowFuse uses Docker Compose to install and manager the required components. Instructions on how to install Docker Compose on your system can be found here:

[https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/)

FlowFuse requires at least Docker Compose v2

These instructions assume you are running Docker on a Linux or MacOS host system.


### DNS

To access the Projects created you will need to set up a wildcard DNS entry that points to the `domain` entered in the `etc/flowforge.yml` file.

e.g. assuming that Docker is running on a machine with IP address `192.168.0.8` then an A record point to  `*.example.com`.

This  will mean that any host at `example.com` will resolve to the `192.168.0.8`.

**Note** When testing locally you can not use the loopback address `127.0.0.1` for this, e.g. in the [`hosts`](https://en.wikipedia.org/wiki/Hosts_(file)) file, as this will resolve to the TCP/IP stack inside each container.

## Installing FlowFuse

### Building Containers

To build the required containers simply run `./build-containers.sh`.

This will build and tag `flowfuse/forge-docker` and `flowfuse/node-red` and `flowfuse/file-server`.

#### flowfuse/flowforge-docker

This container holds the FlowFuse App and the Docker Driver.

#### flowfuse/node-red

This is a basic Node-RED image with the FlowFuse Launcher and the required Node-RED plugins to talk to the FlowFuse Platform.

This is the container you can customize for your deployment.

#### flowfuse/file-server

This holds the Object Store used to allow persistent file storage for Projects running on Docker

## Configuration

Configuration details are stored in the `etc/flowforge.yml` file which is mapped into the `flowforge/forge-docker` container. You will need to edit this file to update the `domain` and `base_url` entries to match the DNS settings.

You also need to update the `VIRTUAL_HOST` entry in the `docker-compose.yml` file to use the same domain as in the `etc/flowforge.yml` file.

You should also update the `email` section to point to a local SMTP server so you can invite users to join teams. 

### Creating Instance

Once the container have been built you can start the FlowFuse by running:

```
docker-compose -p flowforge up -d
```

This will also create a directory called `db` to hold the database files used to store project instance and user information.

## Time-series databases

An Enterprise licence lets each team have its own QuestDB server. It is off by default.

1. Set `TIMESERIES_ENABLED=true` in `.env`.
2. Add a wildcard DNS entry for `*.ts.${DOMAIN}` that points at the Docker host. Each team server is published as `<slug>.ts.${DOMAIN}` through nginx-proxy.
3. Set `vm.max_map_count=1048576` on the Docker host.
4. Start the stack as usual. Forge starts the QuestDB containers itself through the Docker socket and joins them to the compose network. It also writes a per-host nginx-proxy configuration into the shared `nginx-proxy-vhost` volume (mounted at `/etc/nginx/vhost.d` in both forge and nginx-proxy) so that only `/ping`, `/write/v4` and `/read/v1` are reachable from outside, with WebSocket upgrades allowed. Every other path returns 404.

Servers speak QWP (QuestDB Wire Protocol) over WebSocket on the HTTP port, with HTTP basic auth, so no extra port needs to be opened. When `TLS_ENABLED` is set, the hosts get a Let's Encrypt certificate and devices connect over `wss`.

Set `TIMESERIES_ALLOW_PRIVATE_NETWORKS=true` only if team owners will connect their own QuestDB servers that sit on a private network. The platform checks those connections when they are saved, and by default refuses private addresses so the check cannot be used to probe your network.

`TIMESERIES_IMAGE` sets the QuestDB image for new servers (default `questdb/questdb:10.2.0`).

See [Time-series databases](https://flowfuse.com/docs/install/timeseries/) in the FlowFuse documentation for the prerequisites, backups, upgrades and what to do when a disk fills up.

# Upgrading

If upgrading from version before version 1.2.0 you will need to manually create the database for the persistent context store.

To do this you will need to run the following command after starting:

```
docker exec -it flowforge_postgres_1 /docker-entrypoint-initdb.d/setup-context-db.sh
```

# Development Mode

**This is experimental**

If you are actively developing FlowFuse, the following instructions can be used
to run it with the Docker driver using a locally mounted source tree.

1. Ensure that you have all of the FlowFuse source repositories checked out next to each
other - including this repository.

2. Run `npm install` in each repository that has a package.json file.

3. In the `flowforge` repo, run `npm run dev:local` to setup proper dev symlinks
   between the repos.

4. Follow the instructions above to setup DNS.

5. Edit the `etc/flowforge.yml` file in the `flowforge` repository to use the docker driver:
  ```
  port: 3000
  host: 0.0.0.0
  domain: example.com
  base_url: http://forge.example.com
  api_url: http://forge:3000
  
  driver:
    type: docker
    options:
      socket: /tmp/docker.sock
  ```


6. Depending on what OS you are running on, the core project has one binary
  dependency that needs to be rebuilt for it to work inside Docker - `bcrypt`.
  The super hacky way to get that to work is to edit `flowforge/package.json` and
  modify the `serve` task to first reinstall that module:
  ```
  "serve": "npm uninstall bcrypt && npm install bcrypt && npm-run-all --parallel build-watch start-watch"
  ```
  You only need to do this the first time you run under docker - you can then revert
  that change for the subsequent runs.

  **Note:** You will need to reinstall the module when you go back to running outside
  of docker.

7. Start the platform with: `docker-compose -f docker-compose-local-dev.yml up --build` 

  That will start the standard environment, but the `forge` container will have the
  local source tree mounted, and use `npm run serve` to start the code. This means
  it will automatically rebuild/restart whenever source code changes are made.

  
