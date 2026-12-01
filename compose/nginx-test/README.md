# NGINX HTTPS Test

I ran a temporary NGINX container on Vision to test HTTPS with a local
certificate. I used the official `nginx:1.31.10-trixie` image and pinned it
by digest. HTTPS worked on Vision at `127.0.0.1:443`. From Ultron, I
couldn't reach port 80 or 443 over the LAN while the container was running.

After the test, I verified that the container, the HTTPS listener, and the
temporary certificate directory were gone.

## Optional HTTP example

The [Compose example](compose.yaml) uses HTTP on Vision's loopback
interface at port 8080. To repeat the HTTPS test, check the current NGINX
advisories and the image you plan to use. Test from Vision and a second
device on the LAN, then confirm the container and temporary files are
removed.

[NGINX security advisories](https://nginx.org/en/security_advisories.html) ·
[Official NGINX image tags](https://hub.docker.com/_/nginx/tags) ·
[Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)
