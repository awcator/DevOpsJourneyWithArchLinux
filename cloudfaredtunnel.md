```bash
cloudflared tunnel login

create NS records to for your domain
coraline.ns.cloudflare.com
ivan.ns.cloudflare.com

cloudflared tunnel create mytunnel
cloudflared tunnel route dns mytunnel local.awcator.com
```

# Automated
 /home/awcator/.cloudflared/config.yml
```tunnel: a73f27d9-cea8-4c97-9dac-d71a73c3589b
credentials-file: /home/awcator/.cloudflared/a73f27d9-cea8-4c97-9dac-d71a73c3589b.json

ingress:
  - hostname: local.awcator.com
    service: http://localhost:8000
  - service: http_status:404
```

/etc/systemd/system/cloudflared.service
```
[Unit]
Description=Cloudflare Tunnel
After=network-online.target

[Service]
User=awcator
ExecStart=/sbin/cloudflared tunnel run
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

```
sudo systemctl daemon-reload
  sudo systemctl enable --now cloudflared
  sudo systemctl status cloudflared
```
