# NGINX HTTPS Test

Vision ran a temporary container using the official `nginx:1.31.10-trixie`
image pinned by digest. NGINX served HTTPS on `127.0.0.1:443` with a
temporary certificate. While the container was running, Ultron could not
reach either port 80 or 443 over the LAN.

Cleanup was verified for the container, the listener, and the temporary
certificate directory. The HTTPS deployment was temporary.

## Optional HTTP example

The [Compose example](compose.yaml) is a separate loopback HTTP example on
port 8080. For a repeat HTTPS test, review the current advisories, verify
the selected official image, and check access from both Vision and a
second LAN device. Record the image digest and verify cleanup afterward.

[NGINX security advisories](https://nginx.org/en/security_advisories.html) ·
[Official NGINX image tags](https://hub.docker.com/_/nginx/tags) ·
[Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)
