# Build Notes and Roadmap

## What I built

I installed Debian on a desktop, set up key-based SSH, and verified remote
access over Tailscale. I use Docker Compose to run NGINX and Pi-hole.

NGINX serves a home page that I can reach over HTTPS from my Tailscale
network. Pi-hole handles DNS for the server. I tested ordinary lookups and
domain blocking, then confirmed that one iPhone on home Wi-Fi was using it.

## What I checked

The Compose smoke test passed, and the test resources were removed. After
a reboot, I confirmed that SSH, DNS filtering, and the HTTPS home page
worked again.

The health report passed when I started it manually through systemd. An
earlier run failed when the timer caught up after boot. I still need to
verify a regular scheduled run while the server is already on.

[Verified milestones](milestone-status.md) · [NGINX test notes](../compose/nginx-test/README.md)

## What’s next

1. Verify that the daily health report runs successfully on its own.
2. Add direct DNS and HTTPS checks to the report so it can catch a service
   failure even when Docker is still running.
3. Finish testing Pi-hole on one iPhone before adding another device.

Backup and restore testing is on hold until I have a separate drive.
