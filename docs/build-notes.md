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

I enrolled Vision in my Tailscale network on December 2 and verified
key-based SSH from Ultron’s Ubuntu VM to Vision over Tailscale. I checked
Vision’s SSH host key against the key I already trusted on the LAN. I also
confirmed the two-hop login from Windows PowerShell through the Ubuntu VM.
The Tailscale service is enabled at boot, and LAN SSH still works.

Windows can reach Vision directly over Tailscale and verify its SSH host
key. Direct login requires a Windows client key authorized on Vision. I use
the Ubuntu VM’s existing key through the two-hop connection.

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
service startup order. I left the proposed systemd change unapplied while
I wait to verify a scheduled run with Vision already powered on.

I also tested the local health-report assistant. A simulated Docker failure
produced a suggested action for me to review. When I fed it a live report
showing SSH, Docker, and Fail2ban running normally, it had nothing to
suggest. It runs locally and leaves any action to me.

## Private HTTPS and the Vision home page

I first ran a temporary HTTPS test with the official
`nginx:1.31.10-trixie` image pinned by digest. I checked that Ultron
couldn't reach the test over the LAN and verified cleanup afterward.
[NGINX test notes](../compose/nginx-test/README.md)

On December 2, I deployed NGINX as a Docker Compose service. The backend
listens on Vision's loopback interface at port 8080. Tailscale Serve
handles HTTPS and limits access to my Tailscale network. An HTTPS request
from Ultron returned `200` with certificate validation enabled.

I replaced the default NGINX welcome page with a Vision home page and
verified that it loads in the browser over Tailscale.

## Pi-hole pilot

I checked Vision for DNS listeners and found TCP and UDP port 53 available
at the time of the check. Docker Compose accepted the pilot configuration.
The draft keeps the admin interface on loopback and disables Pi-hole DHCP.
The pilot is awaiting deployment and testing on one device.

## What's next

- Choose a test device, confirm its LAN address, and review how access to
  the DNS listener will be limited before starting the pilot. Verify DNS
  resolution, blocking, and rollback on that device.
- Verify a scheduled health report while Vision is already running.
  Check the journal for the boot-time failure.
- Resume the deferred backup and restore test when a separate destination
  is available. Back up the NGINX Compose configuration, home page files,
  Tailscale Serve settings, and health-report files. Restore a sample and
  compare it with the original.

## Later plans

- Look at private file sharing, a dashboard, and a reverse proxy as the
  server takes on more work.
- Build an isolated lab for defensive monitoring and log analysis.
