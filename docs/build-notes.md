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
6. Completed Step 15B. The one-shot `hello-world` Compose test exited
   with status `0`. Runtime `PortBindings={}` and cleanup were verified.
   The validated configuration specified `network_mode: none`. The runtime
   network mode was unrecorded. The image digest was recorded from the local
   tag after cleanup.
7. Upgraded Debian packages and rebooted into kernel
   `6.12.118+deb13-amd64`. At the post-reboot check, SSH, UFW, Fail2ban,
   Docker, and the health timer were active. APT showed no remaining
   upgrades and `dpkg --audit` reported no issues.
8. Verified a manual systemd health report under the dedicated
   `vision-health` account. Enabled the daily timer for 09:00 UTC.
9. Completed a temporary NGINX HTTPS test on loopback with the official
   `nginx:1.31.10-trixie` image pinned by digest. Verified LAN isolation
   and cleanup. See the [NGINX test notes](../compose/nginx-test/README.md).

10. Tested the local health-report assistant. A simulated Docker failure
    produced a proposal for manual review. A live report showed SSH,
    Docker, and Fail2ban active and produced no proposals. The assistant
    runs locally and has no action execution.

## Current checkpoint

Key-based SSH access from Ultron's Ubuntu VM is verified. UFW shows SSH as
the only inbound allow rule. The Fail2ban `sshd` jail is active, and the
effective OpenSSH configuration enables public-key authentication and
disables root, password, and keyboard-interactive login.

The first scheduled health report still needs journal verification. At the
December 1 handoff, the next run was scheduled for December 2, 2026 at
09:00 UTC (3:00 a.m. CST).

## Running update plan

| Milestone | Completion check |
| --- | --- |
| Verify scheduled health reporting | The journal shows a successful timer-triggered health report. |
| Enable private SSH with Tailscale | Ultron opens a fresh key-based SSH session to Vision over the tailnet. LAN SSH remains available for recovery. |
| Back up key files and test recovery | Selected configuration and project files are backed up to a separate destination. A sample restore matches the original. |

## Later system plans

- Pilot Pi-hole on one client and verify DNS recovery before considering
  network-wide use.
- Evaluate private file sharing, a dashboard, a reverse proxy, and other
  private network services as needs arise.
- Explore an isolated lab for defensive monitoring and log analysis.
