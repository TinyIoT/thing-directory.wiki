## Download and Installation
1. Download latest release from [github releases](https://github.com/linksmart/thing-directory/releases)
2. Install:
    ```bash
    sudo dpkg -i thing-directory_<version>_<arch>.deb
    ```
3. Create a config file from the example:
    ```bash
    cp /etc/thing-directory/settings.json.example /etc/thing-directory/settings.json
    ```
4. Customize the configuration file

## Configuration
Config files are at `/etc/thing-directory`. You will find `settings.json` here, also you find the `wot_td_schema.json`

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