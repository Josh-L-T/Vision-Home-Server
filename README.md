# Vision | Debian Home Server

Vision is my bare-metal Debian homelab for practicing Linux administration,
networking, security, and service deployment. I manage it over SSH from
Ultron, my Lenovo Windows 11 Pro laptop. This is an ongoing portfolio
project for my Cyber Warrior Program.

## Hardware

| Component | Specification |
| --- | --- |
| CPU | Intel Core i7-7700K |
| Motherboard | ASUS ROG STRIX Z270E GAMING |
| Memory | 16 GB Corsair DDR4 |
| Storage | Samsung 990 EVO 1 TB NVMe |
| Cooling | NZXT Kraken X62 AIO |

## Current status

- Vision runs Debian on bare metal over wired Ethernet. Key-based OpenSSH
  access from Ultron is verified.
- UFW and the Fail2ban SSH jail are active. OpenSSH has root, password,
  and keyboard-interactive login disabled.
- Docker Compose Step 15B is complete. The one-shot test exited successfully
  with no published ports, and the test resources were cleaned up.
- Read-only health reporting passed a manual run. The daily timer is enabled
  and its first scheduled report is pending verification.
- A temporary NGINX service passed a loopback-only HTTPS test. The test
  container and certificate were removed afterward.

## Project files

- [Build notes and roadmap](docs/build-notes.md)
- [NGINX test notes](compose/nginx-test/README.md)
- [Optional NGINX Compose example](compose/nginx-test/compose.yaml)
