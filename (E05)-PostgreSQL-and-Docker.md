## Create a Docker image
### Create a Docker file
When building an Docker image the process will look for `dockerfile` by default. A different filename can be specified when running a build image command if necessary or required.

### Create a makefile
Rather than run a Docker command, which can be a little longwinded, a makefile will contain multiple alias for the various Docker commands.

### Base image error
FROM python:3-slim as production
FROM python:3.7-slim as production
FROM python:3-slim as production