# Connecting to Hermes

Hermes Mobile talks to the Hermes dashboard. Start the dashboard on the host, then sign in from the app.

> **Security:** Use HTTPS for remote connections. Plain HTTP/WS is for trusted local networks only, because authentication does not encrypt the transport.

## 1. Start the dashboard

On the Hermes host, run one of:

```bash
hermes dashboard                  # loopback only (127.0.0.1:9119), no login
hermes dashboard --host 0.0.0.0   # reachable from your phone, login required
```

A loopback dashboard is reachable from the phone only through an [SSH tunnel](SSH-Tunnel).

When the dashboard binds to a non-loopback address, it refuses to start until an auth provider is set up.
Follow the Hermes [Web Dashboard guide](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard) for everything on the server side:

- [Quick start and options](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard#quick-start) (`--port`, `--host`, `--no-open`)
- [Username/password login](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard#usernamepassword-provider-no-oauth-idp)
- [Remote dashboard setup](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard#remote-dashboard-setup), including running it as a service

## 2. Sign in from the app

Tap **Sign in** on the landing screen and enter the dashboard host and port. The app probes the dashboard and shows only the fields it needs.

**Token only** (dashboard bound to loopback, for example through an SSH tunnel)

- Enter the **Token**. You can find it in `~/.hermes/dashboard-token.txt` or in `~/.hermes/.env` as `HERMES_DASHBOARD_SESSION_TOKEN`.
- The app can also extract the token from the dashboard page for you.

**Username and password** (dashboard on the LAN or internet)

- Enter the **Username** and **Password** you set up for the dashboard.
- The app logs in, stores a session cookie, and requests a WebSocket ticket automatically.

## Connection profiles

To use more than one gateway, add each one in **Settings → Connection profiles** and switch between them there. Each profile stores its own host, port, and token.

## More connection options

- [TLS and mTLS](TLS-and-mTLS): client certificates and private CAs.
- [Cloudflare Access and custom headers](Cloudflare-Access-and-Custom-Headers)
- [SSH tunnel](SSH-Tunnel)
