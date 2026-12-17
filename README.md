# homeops

A 2014 Asus laptop turned into an always-on Ubuntu server that runs my household IT. It is also where I practice hybrid operations: Linux, Docker, Ansible, Terraform, and Azure Arc.

**Status:** in progress. The base server was set up by hand. I'm now moving it into code so it can be rebuilt on any machine.

## What's running

| Piece | What it does |
| --- | --- |
| Ubuntu Server 26.04 LTS | Base OS, patched automatically with unattended-upgrades |
| Tailscale | The only remote access path, plus exit node and subnet router |
| Docker + Compose | Runs each service in its own container |
| Uptime Kuma | Watches the internet connection and both routers |
| ntfy | Sends alerts to my phone |
| Healthchecks.io | Alerts me if the server itself goes silent |

## Design choices

- **No port forwards.** Nothing at home is exposed to the internet. Uptime Kuma listens only on localhost and is published to my private Tailscale network.
- **Something outside the house watches the server.** Uptime Kuma can't report its own outage. The server pings Healthchecks.io every 5 minutes, and I get an alert when the pings stop. I tested it by stopping the pings on purpose.
- **No secrets in this repo.** Real values live in root-only files on the server. Files ending in `.example` show the format.

## Layout

```
stacks/uptime-kuma/   Docker Compose file for Uptime Kuma
heartbeat/            Cron job and example config for the heartbeat
```

## Next

- [ ] Ansible playbook that rebuilds the server from scratch
- [ ] Azure Arc and Azure Monitor, with the Azure side in Terraform
- [ ] Encrypted backups with a tested restore
- [ ] Architecture diagram