# Verified Milestones

## December 3, 2026

- The scheduled systemd health report ran on its own and exited with
  status `0`.
- I tightened SSH access and verified fresh logins over the intended
  paths. The SSH monitor recorded a test alert, and Fail2ban applied and
  removed a block during a controlled test.
- I upgraded Tailscale and confirmed that SSH and private HTTPS still
  worked, Pi-hole resolved and blocked the expected test domains, and
  systemd reported no failed units.

## Earlier work

- The Step 15B Docker Compose smoke test passed. It published no ports,
  and I removed the test resources.
- I set up a private NGINX home page over Tailscale and tested Pi-hole
  on the server and one iPhone.
- I verified that the core services recovered after a restart. The
  CPU and SSD monitor starts at boot, and its warnings and shutdown
  behavior passed simulation.

[Roadmap](build-notes.md)
