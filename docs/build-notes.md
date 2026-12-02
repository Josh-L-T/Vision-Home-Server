# Build Notes and Roadmap

## Server foundation

I installed Debian directly on the hardware and switched to Ethernet after
setup. I configured key-based SSH, then tested access again after replacing
my router. I also verified key-based remote access over Tailscale and
confirmed that local access still worked.

## Docker and system updates

I installed Docker Engine and Compose and separated Compose files from
persistent data. The Step 15B one-shot `hello-world` run exited with status
`0`, published no host ports, and was cleaned up. The Compose configuration
declared `network_mode: none`. The runtime network mode was unrecorded.

After a Debian upgrade, I rebooted and verified that the core services
came back up and the package audit found no issues.

## Private HTTPS home page

I first ran and cleaned up a temporary NGINX HTTPS test. I then deployed a
persistent NGINX home page with private HTTPS through Tailscale Serve.
I verified that HTTPS returned `200` with certificate validation enabled
and that the browser displayed the custom home page.

[NGINX test notes](../compose/nginx-test/README.md)

## Pi-hole pilot

Pi-hole starts automatically and serves as the server’s preferred DNS
resolver. I verified normal DNS resolution and blocking. I also confirmed
that an iPhone on home Wi-Fi continued sending queries to Pi-hole.
Router and Tailscale DNS settings stayed as configured.

## Restart and health reporting

A controlled restart brought back the core services, Pi-hole, and the
HTTPS home page automatically. A manual health report run through
systemd exited with status `0`. An earlier boot-time catch-up report
exited with status `1`. The regular scheduled run still needs
verification.

I tested a local health-report assistant with simulated and live reports.
The simulated failure produced a suggested action for review. The
healthy live report produced no suggestions.

[Milestone status](milestone-status.md)

## What’s next

- Verify a timer-triggered health report while the server is already
  running. Record the trigger time and service exit status.
- Add direct checks for DNS resolution and the HTTPS home page to the
  health report. Test both checks before enabling them in the daily run.
- Monitor the one-device DNS pilot before expanding it.
- Resume backup and restore testing when a separate destination is
  available.

## Later plans

- Evaluate private file sharing, a dashboard, and a reverse proxy as
  the server takes on more work.
- Build an isolated lab for defensive monitoring and log analysis.
