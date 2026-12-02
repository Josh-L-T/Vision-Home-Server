# Vision | Debian Home Server

Vision is the home server I built to get hands-on practice with Debian,
networking, and security during the Cyber Warrior Program. Debian runs
directly on the hardware, and I manage it over SSH from Ultron, my Lenovo
Windows 11 Pro laptop.

## Hardware

| Component | Specification |
| --- | --- |
| CPU | Intel Core i7-7700K |
| Motherboard | ASUS ROG STRIX Z270E GAMING |
| Memory | 16 GB Corsair DDR4 |
| Storage | Samsung 990 EVO 1 TB NVMe |
| Cooling | NZXT Kraken X62 AIO |

## Where things stand

- Vision is connected by Ethernet. I use an SSH key to sign in from Ultron.
  Root, password, and keyboard-interactive SSH logins are disabled.
  UFW and the Fail2ban SSH jail are active.
- The one-shot Docker Compose test (Step 15B) ran successfully with no
  published ports. I cleaned up the test resources afterward.
- I verified key-based SSH to Vision over Tailscale from Ultron’s Ubuntu
  VM, including a login started from Windows PowerShell through the VM.
  SSH over the LAN still works.
- The daily health timer ran when Vision booted after missing its scheduled
  time on December 2. That report failed. A manual run after startup passed,
  and I still need to verify a scheduled run while Vision is already on.
- I tested HTTPS with a temporary NGINX container. It served requests
  from Vision itself, and Ultron couldn't reach it over the LAN.
  The container and temporary certificate have been removed.

## Project files

- [Build notes and roadmap](docs/build-notes.md)
- [NGINX HTTPS test notes](compose/nginx-test/README.md)
- [Optional NGINX Compose example](compose/nginx-test/compose.yaml)
