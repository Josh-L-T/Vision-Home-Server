# Build Notes and Roadmap

## Work completed

1. Installed Debian directly on Vision and switched from installation-time
   Wi-Fi to wired Ethernet.
2. Configured SSH with a passphrase-protected Ed25519 key on Ultron.
   Checked the SSH daemon configuration before reloading the service.
3. Reestablished SSH access after replacing the home router.
4. Confirmed UFW was active and Fail2ban was running.
5. Installed Docker Engine and Compose. Created separate data and Compose
   directories under `/opt/docker`.
6. Installed and tested NGINX on Vision. See the
   [NGINX test notes](../compose/nginx-test/README.md).

## Current checkpoint

SSH access from Ultron was verified again on December 1, 2026. Step 15B
tracks the separate one-shot `hello-world` Compose check with no published
ports. Its result is pending.

## Running update plan

| Milestone | Completion check |
| --- | --- |
| Validate Docker Compose | A one-shot `hello-world` service exits successfully with no published ports. |
| Enable private SSH with Tailscale | Ultron opens a fresh key-based SSH session to Vision over the tailnet. LAN SSH remains available for recovery. |
| Build read-only health checks | An unprivileged Python script reports uptime, memory, disk usage, and the state of OpenSSH, Docker, and Fail2ban. |
| Schedule health reports | A systemd timer runs the checks and the first scheduled report appears in the journal. |
| Back up key files and test recovery | Selected configuration and project files are backed up to a separate destination. A sample restore matches the original. |

## Later system plans

- Pilot Pi-hole on one client and verify DNS recovery before considering
  network-wide use.
- Evaluate private file sharing, a dashboard, a reverse proxy, and other
  private network services as needs arise.
- Explore an isolated lab for defensive monitoring and log analysis.
