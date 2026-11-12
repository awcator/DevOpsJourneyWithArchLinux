```bash
cloudflared tunnel login

create NS records to for your domain
coraline.ns.cloudflare.com
ivan.ns.cloudflare.com

cloudflared tunnel create mytunnel
cloudflared tunnel route dns mytunnel local.awcator.com
```
