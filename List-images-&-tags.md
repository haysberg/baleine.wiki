The `list` command lists all the images on the `faraday` repository. It does not list the images on DockerHub. However, if the image has been pulled before it will appear in the repository as it is also used as a proxy to gain time during deployments.

You can also use the `list` command to list different versions of an image.

***

### Optional arguments
* `--details or -d` is used if you want details on a specific image.
> Example : `baleine list -d my-image` will list all the different tags available for `faraday.repo/my-image`.