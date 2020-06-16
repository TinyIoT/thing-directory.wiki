The directory is published as a [DNS-SD](https://tools.ietf.org/html/rfc6763) service with:
* Service Type: `_wot._tcp`
* Subtype: `_directory` 

The instance name and domain are [configurable](https://github.com/linksmart/thing-directory/wiki/Configuration).

## CLI examples to browse for available service instances
Browse and resolve instances with `_wot._tcp` type and `_directory` subtype:

**Avahi (Linux)**
```bash
$ avahi-browse _directory._sub._wot._tcp -r
+   eth0 IPv6 Local Thing Directory                         _wot._tcp            local
+   eth0 IPv4 Local Thing Directory                         _wot._tcp            local
=   eth0 IPv6 Local Thing Directory                         _wot._tcp            local
   hostname = [raspi.local]
   address = [192.168.1.113]
   port = [8081]
   txt = ["version=master" "td=/td"]
=   eth0 IPv4 Local Thing Directory                         _wot._tcp            local
   hostname = [raspi.local]
   address = [192.168.1.113]
   port = [8081]
   txt = ["version=master" "td=/td"]
```

**Bonjour (macOS/windows)**
```bash
% dns-sd -B _wot._tcp,_directory                       
Browsing for _wot._tcp,_directory
DATE: ---Tue 16 Jun 2020---
11:30:43.391  ...STARTING...
Timestamp     A/R    Flags  if Domain               Service Type         Instance Name
11:30:43.392  Add        2   5 local.               _wot._tcp.           Local Thing Directory
^C

% dns-sd -L "Local Thing Directory" _wot._tcp local
Lookup Local Thing Directory._wot._tcp.local
DATE: ---Tue 16 Jun 2020---
11:30:52.811  ...STARTING...
11:30:52.812  Local\032Thing\032Directory._wot._tcp.local. can be reached at raspi.local.:8081 (interface 5)
 td=/td version=master
^C
```