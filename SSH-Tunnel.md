
If the gateway Webapp is bound to loopback on its own host, or the phone cannot route to it, the app can carry the session over SSH instead of exposing the
gateway. Configure it from **SSH tunnel** on the sign-in screen (next to **Custom headers**) or from **Settings → Connection → SSH tunnel**.

- **SSH server / port / username** is the host the phone can already reach.
- **Remote host / port** is the Webapp address as seen from that SSH server, usually `127.0.0.1` and `9120` (or `9119` on legacy/migrated `hermes dashboard` installs).
- Authentication is either the SSH **password** or an OpenSSH/PEM **private key** with an optional passphrase. Credentials are stored in the app's
  encrypted preferences, never in `server_store.json`.
- The Webapp **URL is unchanged**: the app opens a local forward on `127.0.0.1` and routes that origin's sockets through it, so cookies, TLS/mTLS
  bindings, custom headers and WebSocket URLs keep the identity you configured. `ssh -L 9120:127.0.0.1:9120 user@host` describes the same setup.

## Host keys

Host keys are trusted on first use only. The first connection stops and shows the `SHA256:` fingerprint; nothing is stored until you confirm it.
A **changed** host key fails the connection (use **Forget stored host key** only after you reinstalled the server). The tunnel reconnects with
backoff while it is enabled, and stops on logout or when the connection profile changes.
Requests never fall back to a direct connection while an SSH tunnel is enabled, including during startup and reconnect.
Host-key trust is separate for each SSH host and port.

## Local access

The forward listens on a loopback port on this phone. Other apps on the phone can connect to that port while the tunnel is up.
Enable Webapp authentication when exposing the listener beyond loopback; SSH does not isolate the local forward from other apps on the phone.

The tunnel is an alternative transport, not extra authentication: complete the Hermes sign-in as usual, and keep the SSH server itself patched and
restricted to key authentication where possible.
