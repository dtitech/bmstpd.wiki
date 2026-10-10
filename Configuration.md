Configuration
====================

Main BMSTP daemon configuration is currently done though arguments.
Daemon is under normal circumstances started by /sbin/bridge-stp script, and it's configuration is located in /etc/default/bmstpd.
Bridges and their Ports can have permanent configuration in /etc/mstpd in form of file tree structure.

Daemon Arguments
-------------------

mstpd [-d] [-s] [-m] [-v level]
mstpd [-V]

| Option | Description |
| --- | --- |
| -d | Do not daemonize. mstpd stays in the foreground and logs to standard output instead of syslog(3), unless -s is also given.  Useful for debugging and for running under a service supervisor |
| -s | Log to syslog(3) even when running in the foreground. Implied when daemonizing |
| -m | Disable auto-loading and auto-configuring bridges |
| -v level | Set the log verbosity.  level is an integer: 0 silences all output, 1 prints errors only, 2 (the default) adds informational messages, and 3 adds debug traces.  Higher values up to 100 are accepted but produce no additional detail |
| -V | Print the mstpd version and exit |

/sbin/bridge-stp configuration
-------------------

Configuration is in /etc/default/bmstpd file, this file is in bash script format.

| Variable | Description |
| MANAGE_MSTPD | y (the default) to let bridge-stp start and stop mstpd(8) on demand; n to require that mstpd(8) already be running |
| MSTPD_ARGS | Extra arguments passed to mstpd(8) when it is started, e.g. -v 2. |
| LOGGER | Command used to log error messages. Default: logger -t bridge-stp -s. Set to the empty string to log only to standard error |

Bridges and Ports configuration structure
-------------------

Upon bridge/port instantiation, daemon tries to load configuration files in order. If daemon succeeds in loading a configuration file, loading is terminated in that point.\
All interface/bridge configuration files are located in /etc/mstpd as their root.\

**Bridge loading order:**
- [bridge interface name].conf
- bridge.default

**Interface loading order:**
- [bridge interface name]/[port interface name].conf
- [bridge interface name]/port.default
- port.default

Bridge configuration file options
-------------------

| Option | Parameters |
| --- | --- |
| mode | [stp/rstp/mstp] |
| max-age | [max age] |
| forward-delay | [forward delay] |
| max-hops | [max hops] |
| hello | [hello] |
| ageing | [ageing] |
| tx-hold-count | [count] |
| confid | [numeric id] [name] |
| prio | [bridge priority] |
| mstid | [id] |
| prio <sup>(under mstid)</sup> | [mstid priority] |
| vids <sup>(under mstid)</sup> | [vid/vid span], ... |

Example:
```
mode mstp
confid 1 DEMO
prio 28672

mstid 1
prio 28672
vids 100,110,120

mstid 2
prio 28672
vids 200,210,220

mstid 3
prio 28672
vids 1001-1020
```

Port configuration file options
-------------------

| Option | Parameters |
| --- | --- |
| admin-edge | [yes/no] |
| auto-edge | [yes/no] |
| p2p | [yes/no/auto] |
| rest-role | [yes/no] |
| rest-tcn | [yes/no] |
| bpdu-guard | [yes/no] |
| network | [yes/no] |
| dont-txmt | [yes/no] |
| bpdu-filter | [yes/no] |
| prio | [port priority] |
| int-cost | [internal cost] |
| ext-cost | [external cost] |
| mstid | [id] |
| prio <sup>(under mstid)</sup> | [mstid priority] |
| int-cost <sup>(under mstid)</sup> | [mstid internal cost] |

Example:
```
admin-edge no
auto-edge no
p2p auto
rest-role no
rest-tcn no
bpdu-filter no
prio 128

mstid 1
prio 160

mstid 2
prio 128

mstid 3
prio 160
```
