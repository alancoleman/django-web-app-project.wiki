## Hackershack
* How to make a website with Python and Django - POSTGRES AND DOCKER (E05)
* https://www.youtube.com/watch?v=ZJ33N3ABIa0

The data needs to be moved to a database that can sit outside of the codebase, otherwise the data may not persist when containers are created and destroyed. Also, a file database will not handle multiple connections that well.

Swapping Sqlite out for PostgreSQL is fairly simple.

## PostgreSQL in a docker container

Start by spinning up an instance of PostgreSQL in a Docker container.

1. Open `docker-compose.yml`
2. Add another service under website and db_migrate called postgres
3. Add the database variables
4. Open `settings.py` in the Django app
5. Replace the default database settings with the new PostgreSQL settings
6. Update `requirements/prod.txt` with PostgreSQL
7. Update `Dockerfile` with system dependencies, inlcuding PostgreSQL
8. Run `make build` command to build the dev image
9. Run `make compose-start` and watch the database start in the terminal. There may be some race issues when creating the first time around.

## Volume persistence

PostgeSQL will create a volume when it is created to store the data, this volume will not persist so when the PostgreSQL container is recreated a new database will be built with a new empty volume with a randon name, and of course, not data.

1. Open `docker-compose.yml`
2. Update the postgres service with the name of the volume
3. Create another top level key called `volumes` and reference the volume specified above as the empty key
4. Run `make compose-stop`
5. Run `make compose-start`
6. Run the above stop and start migrations again and notice that it doesn't run the migrations, this is because the volume that's been described before is being reused
7. Run `docker volume ls` and observe the previous volumes with random string titles and the new volume with db-data in the title

## Add a new admin user

Use the make compose-manage-py command to create a new superuser:

`make compose-manage-py cmd="createsuperuser"`

## View the PostgreSQL database
There is a PostgreSQL extension for Azure Data Studio, install the connection and connect using the connection settings set above.

When making a connection take the following into account:
1. Host IP Address: 0.0.0.0
2. Port: 5432



