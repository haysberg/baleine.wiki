The `build` command either downloads a Dockerfile from a remote address, or loads a Dockerfile on disk, and builds it, then saves it to the R2Lab repository.

***

### Mandatory arguments
* `--tags` : The tags that will be given to the image built. Please note that **the first tag will be the primary tag**, meaning all the others will be considered aliases for the first one. 
* Either `--url` or `--file` :
  * `--url`  followed by the HTTPS URL you want to use to grab the Dockerfile
  * `--file` with the (absolute or relative) path to the Dockerfile you want to build