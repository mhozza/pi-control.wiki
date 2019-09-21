Welcome to the pi-control wiki!

## Building the multi-arch image:

`docker buildx build --platform linux/amd64,linux/arm/v7 -t mhozza/pi-control:latest --push -f docker/prod/Dockerfile .`

See also: https://docs.docker.com/docker-for-mac/multi-arch/ and https://docs.docker.com/buildx/working-with-buildx/.
