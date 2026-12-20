Hermes Mobile connects to the Hermes gateway's **Webapp** (default port `9120`). Start the gateway Webapp on the host, then sign in from the app.

> **Security:** Never port-forward port `9120` directly to the public internet over plain HTTP. Use HTTPS (Tailscale Serve, Cloudflare Tunnel, or a TLS reverse proxy) for remote connections. Plain HTTP/WS is for trusted local networks only, because authentication does not encrypt the transport.

## 1. Start the gateway Webapp

On the Hermes host, the gateway Webapp replaces the deprecated standalone `hermes dashboard` and `hermes serve` commands.

### New setups

Run the Webapp directly, or run the gateway as a background service:

```bash
# Run the gateway in the background (systemd / launchd / Task Scheduler)
hermes gateway install
hermes gateway start

# Check Webapp status and active URL
hermes webapp --status

# Or start the Webapp listener directly (loopback 127.0.0.1:9120 by default)
hermes webapp --host 127.0.0.1 --port 9120 --no-open
```

To expose it on a LAN interface directly (for example, `0.0.0.0:9120`):

```bash
hermes webapp --host 0.0.0.0 --no-open
```

A loopback-only Webapp (`127.0.0.1`, `::1`, or `localhost`, with no `webapp.public_url`) is reachable from your phone only through an [SSH tunnel](SSH-Tunnel).

### Migrating from `hermes dashboard` or `hermes serve`

The standalone `hermes dashboard` and `hermes serve` backends are **deprecated and slated for removal**. To move an existing dashboard backend to the gateway:

```bash
hermes gateway migrate --backends           # preview the move and check for blockers
hermes gateway migrate --backends --apply   # apply after reviewing the plan
```

Automatic migration keeps your existing host and port (for example, `:9119` if your old dashboard ran on `9119`). New installs default to `:9120` and need no migration. See [Moving a dashboard backend to the gateway](https://hermesagent.com/docs/user-guide/features/web-dashboard#moving-a-dashboard-backend-to-the-gateway) for full details and exit codes.

## 2. Configure Webapp authentication

When `webapp.host` binds beyond loopback (`0.0.0.0`, `::`, or a LAN/Tailscale IP) or `webapp.public_url` is set to a non-loopback origin, the gateway enables its **sign-in gate** and refuses to start until an auth provider is configured. There is no unauthenticated public-bind mode (`--insecure` is a deprecated no-op).

The gateway ships four bundled sign-in providers (see [Webapp Authentication](https://hermesagent.com/docs/user-guide/features/webapp-auth)):

- **Nous Research (OAuth, recommended):** best choice for Tailscale Serve, Cloudflare Tunnel, TLS reverse proxies, and remote access.
  ```bash
  hermes auth add nous
  hermes webapp register --public-url https://hermes.example.com
  hermes gateway restart --detach
  ```
  For a private LAN without HTTPS, `hermes webapp register --lan` registers the LAN callback URL (note that browsers disable secure-context APIs like clipboard, mic, and notifications on plain HTTP).
- **Self-hosted OIDC:** connect your own OpenID Connect provider (Keycloak, Authentik, Zitadel, Authelia, Auth0, Okta, Google, etc.) via `dashboard.oauth.provider: self-hosted` in `~/.hermes/config.yaml`.
- **Deployment session token:** for secret-managed, token-only setups using `HERMES_DASHBOARD_SESSION_TOKEN` (sent via `Authorization: Bearer` or `X-Hermes-Session-Token`). No browser login flow is shown.
- **Username and password (discouraged):** single shared credential for isolated or offline LANs where OAuth/OIDC is unavailable. Never expose a password-only Webapp to the public internet.
  ```bash
  hermes webapp password --username admin
  hermes gateway restart
  ```

On a reverse proxy or tunnel running on a different container or host than loopback, list its IP or CIDR under `dashboard.trusted_proxies` in `~/.hermes/config.yaml` so `X-Forwarded-Proto` and `X-Forwarded-For` are trusted.

### Official documentation

- [Hermes Desktop and Webapp](https://hermesagent.com/docs/user-guide/desktop#use-the-desktop-workspace-from-a-browser)
- [Webapp Authentication](https://hermesagent.com/docs/user-guide/features/webapp-auth) (Nous OAuth, self-hosted OIDC, session token, basic password, Tailscale Serve, and Cloudflare Tunnel examples)
- [Web Dashboard deprecation and migration](https://hermesagent.com/docs/user-guide/features/web-dashboard#moving-a-dashboard-backend-to-the-gateway)

## 3. Sign in from the app

Tap **Sign in** on the landing screen and enter the Webapp URL (for example, `https://hermes.example.com` or `http://192.168.1.10:9120`). The app probes the server and shows only the login fields that match its configured providers.

**OAuth / OIDC (Nous Portal or self-hosted OIDC)**

- Tap the provider button to complete sign-in in the browser.

**Deployment session token**

- Enter the provisioned `HERMES_DASHBOARD_SESSION_TOKEN` value. The app sends it as a bearer token on REST requests and connects the WebSocket automatically.

**Username and password**

- Enter the **Username** and **Password** configured with `hermes webapp password` (or `dashboard.basic_auth`).
- The app logs in, stores a session cookie, and requests a WebSocket ticket automatically.

## Connection profiles

To use more than one gateway, add each one in **Settings → Connection profiles** and switch between them there. Each profile stores its own host, port, and credentials.

## More connection options

- [TLS and mTLS](TLS-and-mTLS): client certificates, per-server CA restrictions, and user-installed CAs.
- [Cloudflare Access and custom headers](Cloudflare-Access-and-Custom-Headers)
- [SSH tunnel](SSH-Tunnel)
