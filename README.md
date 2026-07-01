# VPS Hysteria2 Config

This repository keeps a public-safe Hysteria2 server setup script and a Clash Verge compatible client config template.

## Files

- `setup-hysteria.sh`: installs and configures Hysteria2 on an Ubuntu VPS.
- `conf.yaml`: Clash Verge local profile for the Hysteria2 node and routing rules.

## Before use

Replace these placeholders before running:

- `YOUR_SERVER_IP`
- `YOUR_HYSTERIA_PASSWORD`

For the server script, prefer passing the password as an environment variable:

```bash
HYSTERIA_PASSWORD='your-strong-password' sudo -E ./setup-hysteria.sh
```

The current template avoids using Bing as the Hysteria2 SNI/masquerade target and routes Bing/Microsoft domains separately. This keeps normal Bing search traffic away from the masquerade target used by the tunnel.

## Safety

Do not commit real passwords, VPS IPs, certificates, private keys, or generated Clash rule caches.