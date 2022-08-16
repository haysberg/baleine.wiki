## The gateway configuration

### DNS & Docker quirks
* By default, containers use `192.168.3.100` as their default DNS server, which means they can resolve names such as `fit01` or `data05`.
* On `faraday`, the `/etc/hosts` file has been modified to point `faraday.repo` to its IP. This modification is also made on the `baleine` host image. This allows us to save images as `faraday.repo/image`. Please note that without a hostname in front of a tag, Docker assumes that we want to upload our image to DockerHub. Also, with just `faraday` docker does not understand that we want to upload our image to the `faraday`  machine, hence the `faraday.repo`.

### SSH
`baleine` uses the SSH configuration located on the gateway. This means that if you can connect to the fit nodes without `baleine`, you can connect with it as well.

If you followed through the [R2Lab tutorial](https://r2lab.inria.fr/tuto-010-registration.md) that should be done already.

## The baleine config file

You will find an example of the baleine.config file located at `/etc/baleine/baleine.config`.

The configuration file uses the `dotenv` format. You can overwrite values temporarily by setting environment variables, in case you need to change a value for a limited time.

For example : 
`SAVE_PORT=443 baleine deploy [ARGS]`

You will find comments explaining each line in this example.

```ini
#URL that will be called when listing available images
REGISTRY_URL = "faraday"

#URL that will be transmitted to the slave nodes to save images
SAVE_URL = "faraday.repo"

#Protocol used to communicate with the Docker repo
REGISTRY_PROTOCOL = "http://"

#The name of the rhubarbe image deployed when using --bootstrap without a value
DEFAULT_BOOTSTRAP_IMAGE="baleine"

#The port used to save the different images
SAVE_PORT = 80

#The DNS server provided to the Docker containers. This does NOT affect the host OS.
DNS_ADDR = "192.168.3.100"
```

## Containers

### Connecting to a container
To connect to a container, simply connect as `root` on port `2222`. Something like `ssh -P 2222 root@fit01` should work without any issues if the container is running.

### Container behavior depending on the base image
Depending on what image is used by default to build the Docker image that you're using, you might need to add options using the `--options` argument to give additional arguments to the Docker runtime.

This is the case with the `faraday.repo/tutorial` image, which is based on Ubuntu. You will need to add the `-d -t` options to the container for it to not exit immediately. This is a known behavior for the Ubuntu image, and it's not a bug.