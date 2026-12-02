# NGINX HTTPS Test

Before deploying the private home page, I tested NGINX in a temporary
container with a local certificate. HTTPS worked on the server, and I
confirmed that the test was unreachable from another device on the LAN.
I removed the test container and certificate afterward.

The [Compose example](compose.yaml) is a small HTTP example for local use.
The current HTTPS setup is covered in the [build notes](../../docs/build-notes.md).
