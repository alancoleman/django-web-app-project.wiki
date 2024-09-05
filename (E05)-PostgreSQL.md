The data needs to be moved to a database that can sit outside of the codebase, otherwise the data may not persist when containers are created and destroyed. Also, a file database will not handle multiple connections that well.

Swapping Sqlite out for PostgreSQL is fairly simple.

## PostgreSQL in a docker container

Start by spinning up an instance of PostgreSQL in a Docker container.

1. Open `docker-compse.yml`
2. Add another service under website and db_migrate called postgres
3. Add the database variables
4. Open `settings.py` in the Django app
5. Replace the default database settings with the new PostgreSQL settings
6. Update `requirements/prod.txt` with PostgreSQL
7. Update `Dockerfile` with system dependencies, inlcuding PostgreSQL
8. Run `make build` command to build the dev image
9. Run make compose-start and watch the database start in the terminal. There may be some race issues when creating the first time around.

