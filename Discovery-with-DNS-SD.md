The directory is published as a [DNS-SD](https://tools.ietf.org/html/rfc6763) service with:
* Service Type: `_wot._tcp`
* Subtype: `_directory` 

The instance name and domain are [configurable](https://github.com/linksmart/thing-directory/wiki/Configuration).

## CLI examples to browse for available service instances
Browse `_wot._tcp` services:
```
# Avahi Linux
$ avahi-browse _wot._tcp

# Bonjour macOS
$ dns-sd -B _wot._tcp 
```

Browse `_wot._tcp` services with `_directory` subtype:
```bash
# Avahi Linux
$ avahi-browse _directory._sub._wot._tcp

# Bonjour macOS
$ dns-sd -B _wot._tcp,_directory 
```