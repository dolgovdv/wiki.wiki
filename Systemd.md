# create service systemd
vim /etc/systemd/system/nodejs-metadata.service 

```[Unit]```
```Description=nodejs-metadata```
```After=syslog.target```

`[Service]`
`Restart=always`
`user=nodejs`
`Environtment=NODE_ENV=production PORT=3000`
`WorkingDirectory=/opt/nodejs/projects/metadata`
`ExecStart=/usr/bin/node app.js`

`[Install]`
`WantedBy=multi-user.target`

`systemctl status nodejs-metadata`

//restart daemon
systemctl daemon-reload