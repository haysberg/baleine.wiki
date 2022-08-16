The `save` command saves the container running on a node as a new image, and uploads it to the `faraday` Docker registry so you can use it later.

***

### Mandatory arguments
* `--name` : The name of the image on the repository 
> Please note that to reuse this image, you will need to reference it using the Docker format. This means that when using the `deploy` command, you will use the following format : `baleine deploy --image faraday/<your-image>[:optional-semver]`

* `--node or -n` : The node you want to export as an image
> This argument takes a single node as a value !