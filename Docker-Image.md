## Update Docker Image
To update the Docker image, modify `Dockerfile` and build the image via
`docker build -t hyrise/opossum-ci:$TAG .`

You can either reuse the current tag (caution: you will override the old image) or specify a new tag to keep the old image. When using a new tag, update the `Jenkinsfile` to use the new image.

Login to the docker registry using `docker login` and push your new image to the docker registry via `docker push hyrise/opossum-ci:$TAG`. You will need a docker hub account that is a member of the hyrise organization to be able to push images. Talk to the maintainers to get your account added. There is a common docker.com account created for our project's shared HPI mail address.

### Add dependencies
There are 2 places to add dependencies: `install_dependencies.sh` and `Dockerfile`

We run the `install_dependencies.sh` script before each build on the jenkins server. This ensures we have all required dependencies installed there and allows developers to add dependencies without having to push a new docker image.

To keep the time for installing these packages low, we add these dependencies also to the `Dockerfile`. (Packages already in the image will be skipped during install_dependencies.sh execution which speeds up jenkins builds)

So if you need to modify dependencies, add them to both `install_dependencies.sh` and `Dockerfile` and push the new image.