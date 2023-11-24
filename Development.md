# Docker

## Build

```
docker compose build
```

## Execution

```
docker compose up -d
```

To access the shell, run:

```
docker compose exec -ti frontend /bin/bash
```

## Running commands inside the docker container

If the 'frontend' service is already running (ex.: you used `docker compose up -d`), then just use the existing container to run your command

```
docker compose exec frontend COMMAND
```

Otherwise, if it's NOT running, you'll have to create a new container, run your command, and then remove it after its done (--rm)

```
docker compose run --rm frontend COMMAND
```

> It's preferable to run `docker compose up -d` and then use `docker compose exec frontend COMMAND` instead of `docker compose run`

# Node

> the following sections assume the 'frontend' service is already running. If you get any errors, refer to [Docker](#Docker)

> You could also just access the shell and run each command as you normally would on a regular node project.

## Install dependencies from package.json

If someone adds a new dependency to package.json, you'll have to install it locally too

```
docker compose exec frontend npm install
```

Alternatively, you could also run `docker compose build`, but it might take longer to finish.

## Add dependencies

Add dependency (vue, vuetify, etc.)

```
docker compose exec frontend npm install PACKAGE
```

Add dev dependency (test framework, mock, linter, formatter, etc.)

```
docker compose exec frontend npm install --save-dev PACKAGE
```

## Update dependencies

Check if any module in your `node_modules` is outdated

```
docker compose exec frontend npm outdated
```

Update them and save the new version numbers to package.json

```
docker compose exec frontend npm update --save
```

> [!CAUTION]  
> only update dependencies when necessary/when you know what you're doing

## NPM scripts

```
docker compose exec frontend npm run SCRIPT
```

> [!NOTE]
> if the script uses the network, you may need to expose the port number on docker-compose.yaml

## Debug `npm install`

Since `docker compose build` does't show the logs, best I can do at the moment is go inside the container and manually run `npm install`

```
docker compose exec -ti frontend /bin/bash
# rm -rf node_modules/*
# npm install --loglevel verbose
```