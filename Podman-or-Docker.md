Podman and Docker are both containerizers that should be interchangeable for the purpose of this project. 

The following commands should be interchangeable, just switch `docker` for `podman`.

# Installation

## Docker Site

https://docs.docker.com/get-docker/

## Podman Site

https://podman.io/

# Setting up the Image

`docker pull [your environment (ubuntu:latest is a good default)]`

Verify that the image was successfully installed.

`docker images`

# Run the Container

`docker run -ti [image name] -v [location of code]:/[internal location] bash`

# Setting up the Environment

The environment setup will be dependant on the image that you are using. If you are running a basic python image then there isn't much to do. If you have a stripped down Linux base then you may need to update the image and install compilers.

# Saving your Container

Your code will be located in a volume on your device. The container can be saved by committing its changes.

`docker commit [container] [container name]`