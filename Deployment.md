The directory is available as Docker Images as well as binaries for various architectures.

## Docker
Run the latest build of Thing Directory with the default [configuration file](https://github.com/linksmart/thing-directory/blob/master/sample_conf/thing-directory.json) and [TD schema](https://github.com/linksmart/thing-directory/blob/master/wot/wot_td_schema.json):
```
docker run -p 8081:8081 linksmart/td
```
The index of the HTTP API should now be accessible at: http://localhost:8081

To run a stable version of the directory, use tagged images. The tags are listed [here](https://hub.docker.com/r/linksmart/td/tags) and are similar to those on the repository.

The service [configurations](https://github.com/linksmart/thing-directory/wiki/Configuration) can be changed using environment variables. The service configuration file as well as the TD schema can be replaced by mounting a directory and providing the paths in CLI arguments. For more information about the CLI arguments, set `--help` flag.

## Binary Distribution
1. Download the binary distribution and configuration file from [releases](https://github.com/linksmart/thing-directory/releases)
2. Download the WoT Thing Description JSON Schema document. E.g. [wot_td_schema.json](https://raw.githubusercontent.com/linksmart/thing-directory/master/wot/wot_td_schema.json)
3. Run, e.g. in Linux/AMD64:
```
./thing-directory-linux-amd64 --conf ./thing-directory.json --schema ./wot_td_schema.json
```
For more information about the CLI arguments, set `--help` flag.

Refer to [configurations](https://github.com/linksmart/thing-directory/wiki/Configuration) for details on the configuration parameters.

## Debian Package
See [Debian Package](Debian-Package)