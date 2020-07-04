## Download and Installation
1. Download latest release from [github releases](https://github.com/linksmart/thing-directory/releases)
2. Install:
    ```bash
    sudo dpkg -i thing-directory_<version>_<arch>.deb
    ```

## Configuration
Configuration files are at `/etc/thing-directory`:
* `settings.json` is the server configuration file
* `wot_td_schema.json` is the TD schema

[More about configuration](Configuration)

## Service handling
The service is activated during installation, but it does not start automatically.  

You can start and stop the service with `systemctl`
* Start `systemctl start thing-directory.service`
* Stop `systemctl stop thing-directory.service`
* Restart `systemctl restart thing-directory.service`
* Status `systemctl status thing-directory.service`

## Logs
Logs can be queried using journalctl: `journalctl -u thing-directory`