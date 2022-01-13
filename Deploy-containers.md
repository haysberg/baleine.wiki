The `deploy` command is used to pull a container image from a repository and run it with the provided options and command on the selected nodes.

***

### Mandatory arguments
* `image` : The image argument describes what docker image you are deploying on the node. You can give it an image on Faraday or an image from DockerHub. 
> For example : `r2dock deploy --image ubuntu` will deploy the ubuntu image.
> `r2dock deploy --image faraday/my-image` will deploy your custom image from the faraday repository.


***


### Optional arguments
* `--options or -o` describes the [Docker options](https://docs.docker.com/engine/reference/run/#operator-exclusive-options) you want to pass to the container.
> Example : `r2dock deploy --image ubuntu --options -t -d` will pass the Docker `-t` & `-d` options which make the Ubuntu machine run in the background. Combining the two options avoids the default Ubuntu image behavior which is to shutdown just after going up.

* `--nodes or -n` is a list of the nodes you want to target with your current command.
> Example : `r2dock deploy --nodes 5 --image ubuntu` will deploy the `ubuntu` image on node fit05.
> Please note that when passing multiple nodes separated by spaces, you have to use quotes : `r2dock deploy --nodes "5-10 12" --image ubuntu`

* `--bootstrap or -b` will run `rload <image>` on the nodes, will run `rwait` and THEN will deploy the Docker container you want to deploy. Deploys r2dock by default. You can specify a different .ndz image if needed.
> Example : `r2dock deploy --bootstrap --image ubuntu` will deploy r2dock
> Another example : `r2dock deploy --bootstrap ubuntu-1604 --image ubuntu` will deploy Ubuntu 16.04

* `--command` allows you to override the default command listed in the docker container you are using. A lot of containers run a file like `entrypoint.sh` when the container is launched. By using this option you can override that to make it run the command you want instead.
> Example : `r2dock deploy -i ubuntu --command ls -al && pwd`