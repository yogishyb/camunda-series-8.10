# camunda-series-8.10ggg





docker compose -f infra/docker-compose.yml up -d


docker compose -f infra/docker-compose.yml stop
docker compose -f infra/docker-compose.yml start
docker compose -f infra/docker-compose.yml restart camunda

# Remove Compose containers/networks, keep named volumes
`docker compose -f infra/docker-compose.yml down
`


Keep data for the next startup.

`docker compose -f infra/docker-compose.yml down --remove-orphans
`

Reset data and keep downloaded images.

`docker compose -f infra/docker-compose.yml down -v --remove-orphans
`

Full reset including service images.

`docker compose -f infra/docker-compose.yml down -v --rmi all --remove-orphans
`