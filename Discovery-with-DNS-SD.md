Browse `_wot._tcp` services:
```
# Linux
$ avahi-browse _wot._tcp

# macOS
$ dns-sd -B _wot._tcp,_directory 
```

Browse `_wot._tcp` services with `_directory` subtype:
```bash
# Linux
$ avahi-browse _directory._sub._wot._tcp

# macOS
$ dns-sd -B _wot._tcp,_directory 
```