## Docker installation
- Check if `docker-compose` installed: `docker-compose version` (NB. If you installed Docker Desktop/Toolbox for either Windows or Mac, you already have Docker Compose!)

## Run a `docker-compose.yml` file
- `docker-compose up` (if compose file is called `docker-compose.yaml`)
- `docker-compose -f <compose file> up` (if compose file is called something other than `docker-compose.yaml`)

## Build your images
- `docker compose build`

## List all docker containers (running and stopped)
- docker ps --all