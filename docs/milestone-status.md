# Milestone Status

## Step 15B — Docker Compose smoke test

Complete. The one-shot `hello-world` run exited with status `0`. Docker
reported no published ports, and cleanup was verified. The Compose file
declared `network_mode: none`. The runtime network mode was unrecorded.
The image digest was checked from the local tag after cleanup.

## Pi-hole pilot

The local pilot passed. DNS lookups worked over UDP and TCP, and a test
domain was blocked. The existing home page passed its follow-up check.

## Next checkpoint

Verify a scheduled health report and record the service exit status.
Backup and restore testing is deferred.
