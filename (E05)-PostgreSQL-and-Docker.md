## Create a Docker image
### Create a Docker file
When building an Docker image the process will look for `dockerfile` by default. A different filename can be specified when running a build image command if necessary or required.

### Create a makefile
Rather than run a Docker command, which can be a little longwinded, a makefile will contain multiple alias for the various Docker commands.

### Base image error

When attempting to run a build Docker command there may be an error with the example code that looks something like the following: `ERROR: No matching distribution found for Django==5.0.3`

This occurs because the base image does not satisfy the requirement for Django 5.0.3. In this scenario the base images is changed from `python:3.7-slim` to `python:3-slim`

### Build an image

run `make build` in the terminal and observe the newly created image in Docker Desktop or by running `docker images` in the terminal.

