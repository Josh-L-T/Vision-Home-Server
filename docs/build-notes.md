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

I added a thermal monitor for the CPU and SSD. It starts at boot, logs
warnings, and can shut the server down gracefully if it stays too hot.
The warning and shutdown behavior passed simulation.

[Verified milestones](milestone-status.md) · [NGINX test notes](../compose/nginx-test/README.md)

## What’s next

1. Verify that the daily health report runs successfully on its own.
2. Test thermal warning notifications on iPhone and add an external
   check that alerts me if the server stops checking in.
3. Add direct DNS and HTTPS checks to the health report.
4. Finish testing Pi-hole on one iPhone before adding another device.

Backup and restore testing is on hold until I have a separate drive.
