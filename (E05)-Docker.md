## Hackershack
* How to make a website with Python and Django - POSTGRES AND DOCKER (E05)
* https://www.youtube.com/watch?v=ZJ33N3ABIa0

# Create a Docker image
## Create a Docker file
When building an Docker image the process will look for `dockerfile` by default. A different filename can be specified when running a build image command if necessary or required.

## Create a makefile
Rather than run a Docker command, which can be a little longwinded, a makefile will contain multiple alias for the various Docker commands.

### Base image error

When attempting to run a build Docker command there may be an error with the example code that looks something like the following: `ERROR: No matching distribution found for Django==5.0.3`

This occurs because the base image does not satisfy the requirement for Django 5.0.3. In this scenario the base images is changed from `python:3.7-slim` to `python:3-slim`

## Build an image

run `make build` in the terminal and observe the newly created image in Docker Desktop or by running `docker images` in the terminal.

## Targeting different images in Dockerfile

Different images can be built from the same Dockerfile by targeting when running a Docker command. In this project example the first image to be defined is the production image, the second is development. It stands to reason that for development everything that is required for production will be required and probably some more.

### Production
With the above in mind and given that Dockerfile runs sequentially, not specifying a target will create production and overwrite with what is required for development. To create a development image run the `make build` command which relates to something like this in the Makefile:  `docker build --force-rm $(options) -t hackershack-website-tutorial:latest .`

### Development
To create a production image run the `make build-prod` command which relates to something like this in the Makefile:  `	$(MAKE) build options="--target production"` Note the target options that weren't present when building development. In this scenario the production image will build and will stop before the development overwrite.

## Docker compose
Above, a Docker image was created for the sample application. This Docker image is going to be running inside a container, which as we know is not a virtual machine but similar. To control the image and run migrations a Docker compose file can be used, for example spinning up another image for a database. This consolidates commands that may have to be run sequentially in a set of terminal tabs.

1. Build a docker-compose.yml file, see the example, initially it will be without the PostgreSQL Database
2. Add a `compose-start:` Docker Compose CLI command to the Makefile
3. Add a `compose-stop:` Docker Compose CLI command to the Makefile
4. Add a `compose-manage-py:` Docker Compose CLI command to the Makefile

### Notes on compose-manage-py
This command allows the running of an arbitrary services:

`compose-manage-py:`
	`docker compose run --rm $(options) website python manage.py $(cmd)`

It could for example be used to run make migrations by running the following in the terminal:

`make compose-manage-py cmd="makemigrations" `

# Create a container
## Use Docker compose to create a container

1. Run the `make compose-start` command to create and start a container.
2. Observe the container in Docker Desktop or run `docker ps -all` in the terminal

## Hot reload
In this example the docker compose file uses the `x-service-volumes` variable to allow for hot reload. This means that if the code is updated in the codebase then the application updates in the container. The only reason there would be to build an image would be a change in the dependencies.

Update a python file in the codebase and observer to container output react accordingly.

## Stop a container
1. Run the `make compose-stop` command to stop and remove any container and associated networks.
2. Observe the containers, or lack of them, in Docker Desktop or run `docker ps -all` in the terminal

# Additional migrations before the website starts

At this stage in the project we're not using a postgreSQL database, still the sqlite file. The database migrations that have previously been ran in the terminal with the `python manage.py migrate` command, can now be added to Docker Compose.

Restart the container using the`make compose-start` command and observe the migrations in the terminal output.

The docker-compose.yml service should now look something like this:










