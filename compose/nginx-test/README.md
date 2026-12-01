# NGINX Compose Test

NGINX was installed and tested on Vision. The deployment method, exact
version, and test output are pending documentation. The Compose file in this
directory is an optional example for repeating the test.

## For a repeat test

- Verify the current NGINX advisories and select a patched official image.
  The example uses `nginx:1.30.7-alpine`, which contains the November 18
  upstream fixes. Record the exact image digest and verify the version in the
  running container.
- Review Debian kernel security updates and verify the running kernel on
  Vision before starting the test.
- Use Docker Engine 28 or newer for the `127.0.0.1:8080` binding. Verify the
  HTTP response from Vision and confirm the port is unreachable from Ultron
  over the LAN. Keep the router free of port forwards for the test.
- Enable the `nginx-test` Compose profile only for the test and remove the
  test container afterward.

[NGINX security advisories](https://nginx.org/en/security_advisories.html) ·
[Official NGINX image tags](https://hub.docker.com/_/nginx/tags) ·
[Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)
