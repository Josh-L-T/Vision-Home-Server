# Milestone Status

## Step 15B — Docker Compose smoke test

Complete. The one-shot `hello-world` run exited with status `0`. Docker
reported no published ports, and cleanup was verified. The Compose file
declared `network_mode: none`. The runtime network mode was unrecorded.
The image digest was checked from the local tag after cleanup.

## Restart and health check

I verified a clean restart. The core services, DNS filtering, and private
home page recovered automatically. A manual systemd health report exited
with status `0`.

## Pi-hole pilot

Pi-hole starts automatically and serves as the preferred DNS resolver
on the server. I verified normal lookups and blocking, then confirmed
that one iPhone continued sending DNS queries during the Wi-Fi pilot.
Router and Tailscale DNS settings stayed as configured.

## Next checkpoint

Verify a timer-triggered health report, then add DNS and home-page checks
to the report. Backup and restore testing remains deferred.
