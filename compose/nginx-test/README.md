# NGINX HTTPS Test

I used a temporary container and local certificate to verify that
NGINX could serve HTTPS on the server. The test was unreachable from
another device on the LAN. I removed the container and certificate
afterward.

The [Compose example](compose.yaml) is for local HTTP testing.
See [verified milestones](../../docs/milestone-status.md) for the deployed setup.
