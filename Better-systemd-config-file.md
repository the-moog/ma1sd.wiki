/var/log/syslog can get far too noisy to be able to properly debug.
Here is a better service config

/etc/systemd/system/ma1sd.service

```
[Unit]
Description=ma1sd
After=syslog.target

[Service]
User=ma1sd
Group=matrix-synapse
ExecStart=/bin/sh -c 'exec /usr/bin/ma1sd -v -c /etc/ma1sd/ma1sd.yaml >>/var/log/matrix-synapse/ma1sd.log 2>&1'

[Install]
WantedBy=multi-user.target
```