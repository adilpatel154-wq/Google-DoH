# AdGuard Home on Railway

This project deploys AdGuard Home on Railway with:

- Google DNS over HTTPS (DoH) upstream
- A default StevenBlack blocklist
- Ports exposed: 53 (DNS), 3000 (Web UI)

## Deployment Instructions

1. Fork this repo or clone it locally.

2. Login to Railway CLI or go to https://railway.app

3. Create a new project and link this repo.

4. Add a persistent volume in Railway, mount it to `/opt/adguardhome/conf` and `/opt/adguardhome/work` in the service settings.

5. Deploy the service.

6. Access the AdGuard Home Web UI at `https://your-railway-url:3000`

7. Customize blocklists or other settings in the UI or by editing `AdGuardHome.yaml`.

## Notes

- DNS over UDP/TCP port 53 must be open.
- Use Railway's port forwarding to route traffic as needed.
