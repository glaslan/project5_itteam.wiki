Podman and Docker are both containerizers that should be interchangeable for the purpose of this project. 

The following commands should be interchangeable, just switch `docker` for `podman`.

# Installation

## Docker Site

https://docs.docker.com/get-docker/

## Podman Site

https://podman.io/

# Setting up the Environment

The environment setup will be dependant on the image that you are using. If you are running a basic python image then there isn't much to do. If you have a stripped down Linux base then you may need to update the image and install compilers.

We will be using DockerFiles or ContainerFiles to ensure that the container can be reproduced on the server. 
A reference for DockerFiles can be found here: https://docs.docker.com/reference/dockerfile/
And a reference for ContainerFiles: https://github.com/containers/common/blob/main/docs/Containerfile.5.md

These two files should be interchangeable. If there is a Docker-only command please exclude it from your file as it will cause issues with Podman on the server.

The docker file is essentially a recipe that tells us which image to pull, how to set up the code volumes, and what extras to install in the container. All things that you would normally do via commands or in the Docker/Podman desktop app should be written into a ContainerFile so that it is reproducible on the server.

**Ensure that you use relative locations when making the ContainerFile so that volume inclusion is not system dependant.** 

# Saving your Container

Saving your ContainerFile will save your container as you can rebuild your container exactly as it was by using this file. Please note that the container will not save your code, that must be saved in a persistent volume.

# Getting it to the Server

Push your ContainerFile and your code volume to a branch named `server` in your Github repo and share the link with the IT team. We will rebuild the container on the server and include your volume. **Please ensure that your code is tested and all green prior to pushing to your `server` branch.**