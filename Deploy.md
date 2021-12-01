## Deploy

The `deploy` command is used to pull a container image from a repository and run it with the provided options and command on the selected nodes.

***

### Mandatory arguments
* `image` : The image argument describes what docker image you are deploying on the node. You can give it an image on Faraday or an image from DockerHub. 
> For example : `r2dock deploy --image ubuntu` will deploy the ubuntu image.
> `r2dock deploy --image faraday/my-image` will deploy your custom image from the faraday repository.


***


### Optional arguments
* `options` describes the [Docker options](https://docs.docker.com/engine/reference/run/#operator-exclusive-options) you want to pass to the container.
> Example : `r2dock deploy --image ubuntu --options -t -d` will pass the Docker `-t` & `-d` options which make the Ubuntu machine run in the background. Combining the two options avoids the default Ubuntu image behavior which is to shutdown just after going up.

* `nodes`
* `bootstrap`
* `ndz`
* `command`