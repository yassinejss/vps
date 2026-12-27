# Copilot VPS Agent

Private browser chat for GitHub Copilot SDK on your Ubuntu VPS. This release uses **allow-all** permission mode: Copilot can run shell commands and edit files automatically without per-action approval.

## Download on your VPS

```bash
git clone https://github.com/yassinejss/vps.git /opt/copilot-vps-agent-release
cd /opt/copilot-vps-agent-release
mkdir -p /opt/copilot-agent-new
base64 -d copilot-vps-agent-1.0.0.tar.gz.b64 | tar -xz --strip-components=1 -C /opt/copilot-agent-new
```

If you already have an app at `/opt/copilot-agent`, preserve its environment file before testing the new version:

```bash
test ! -f /opt/copilot-agent/.env || cp /opt/copilot-agent/.env /opt/copilot-agent-new/.env
chmod 600 /opt/copilot-agent-new/.env 2>/dev/null || true
cd /opt/copilot-agent-new
npm install
npm run check
```

Configure `.env` from `.env.example` if this is a fresh install, authenticate Copilot CLI as the Linux user that will run the service, then start with `npm start`.

## Important: allow-all

SDK operations are automatically approved. The real permissions are those of the Linux account running Node.js. Running the app as root means Copilot commands run as root and can alter the whole VPS. Keep this website behind Cloudflare Access, use a long unique password, and keep backups. The recommended systemd example uses a dedicated Linux account.

Full setup, configuration, and security notes are in the extracted `README.md` inside the release bundle.
