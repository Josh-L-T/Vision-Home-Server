# Build Notes and Roadmap

## Getting Vision online

I installed Debian directly on Vision and moved it from Wi-Fi to Ethernet
after setup. I configured SSH with a passphrase-protected Ed25519 key on
Ultron, checked the SSH configuration before reloading the service, and
tested the connection again after replacing my router.

SSH from Ultron's Ubuntu VM works with the key. UFW lists SSH as its only
inbound allow rule, and the Fail2ban `sshd` jail is active. Root, password,
and keyboard-interactive SSH logins are disabled.

## Remote access

I enrolled Vision in my Tailscale network on December 2. The Tailscale
service is running and enabled at boot, and SSH over the LAN still works.
My first test from Ultron timed out. Windows had no Tailscale route to
Vision at the time, so SSH from Ultron over Tailscale is still unverified.

## Docker and system updates

I installed Docker Engine and Compose and created separate directories for
Compose files and persistent data under `/opt/docker`.

For Step 15B, the one-shot `hello-world` Compose test exited with status
`0`. Docker reported `PortBindings={}`, and the test resources were cleaned
up. The Compose file specified `network_mode: none`. I still have only the
configuration value for network mode. I recorded the image digest from the
local tag after cleanup.

After upgrading Debian, I rebooted into kernel `6.12.118+deb13-amd64` and
checked that SSH, UFW, Fail2ban, Docker, and the health timer were all
active. APT showed no updates left to install, and `dpkg --audit` reported
no issues.

## Health reporting

The health report runs under the dedicated `vision-health` account. The
systemd timer is set for 09:00 UTC every day. Vision was off at the
scheduled time on December 2, 2026. The timer caught up at 10:22 a.m. CST
when Vision booted, and the report exited with status `1`. The script
passed when run manually after startup. The failure may be related to
service startup order. I still need to confirm the cause in the journal.

I also tested the local health-report assistant. A simulated Docker failure
produced a suggested action for me to review. When I fed it a live report
showing SSH, Docker, and Fail2ban running normally, it had nothing to
suggest. It runs locally and leaves any action to me.

## NGINX test

I ran a temporary HTTPS test on Vision with the official
`nginx:1.31.10-trixie` image pinned by digest. I checked that Ultron couldn't
reach the test over the LAN and verified cleanup afterward.
[NGINX test notes](../compose/nginx-test/README.md)

## What's next

1. Verify a scheduled health report while Vision is already running.
   Check the journal for the boot-time failure.
2. Connect Ultron to the same Tailscale network and verify key-based SSH
   to Vision over Tailscale.
3. Choose a backup destination separate from Vision's internal SSD.
   Back up the Compose configuration and health-report files, then
   restore a sample and compare it with the original.

## Later plans

- Try Pi-hole on one device and make sure I can restore DNS before rolling
  it out across the network.
- Look at private file sharing, a dashboard, and a reverse proxy as the
  server takes on more work.
- Build an isolated lab for defensive monitoring and log analysis.
