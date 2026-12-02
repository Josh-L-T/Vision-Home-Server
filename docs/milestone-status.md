# Verified Milestones

- **Docker Compose:** The Step 15B `hello-world` test exited with status
  `0` and published no ports. I verified cleanup. The Compose file
  specified `network_mode: none`.
- **Private access:** Key-based SSH over Tailscale worked, and the NGINX
  home page returned HTTP 200 over private HTTPS.
- **Restart:** SSH, Pi-hole, and NGINX came back after a reboot. A manual
  health report run through systemd exited with status `0`.
- **Pi-hole:** DNS lookups worked over UDP and TCP, a test domain was
  blocked, and one iPhone continued sending queries during the Wi-Fi pilot.
- **Thermal protection:** The CPU and SSD monitor is active and enabled
  at boot. Warning levels and graceful shutdown triggers passed simulation.

[Build notes and roadmap](build-notes.md)
