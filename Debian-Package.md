# Debian Package
## Download and Installation
* Download latest release from github `https://github.com/linksmart/thing-directory/releases`
* Install with `sudo dpkg -i thing-directory_v1.0.0-beta.14_amd64.deb`
## Configuration
Config files are at `/etc/thing-directory`. You will find `settings.json` here, also you find the `wot_td_schema.json`

[More about configuration](Configuration)
## Start and Stop
You can start and stop the service with `systemctl`
* Starting `systemctl start thing-directory.service`
* Stopping `systemctl stop thing-directory.service`
* Restart `systemctl restart thing-directory.service`
* Status `systemctl status thing-directory.service`