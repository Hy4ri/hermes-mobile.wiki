# App lock and profile lock

## App lock

**Settings → Behavior → App lock** adds a local UI privacy gate, off by default.
Enabling or disabling it requires successful system authentication. Android 10+
offers strong biometrics or the device credential; Android 8–9 uses the system
PIN/pattern/password confirmation activity.

Enabled cold starts always require authentication. Background returns lock after
the selected timeout: immediately, 30 seconds (default), 1 minute, or 5 minutes.
Screen off always locks, independently of that timeout. Tap **Unlock** to authenticate;
cancelled/failed prompts stay locked and do not automatically reopen. Authorization
survives activity rotation, but is never saved across process death. The current
navigation, unsent drafts, dialog forms, and live ViewModel work are retained behind
the gate. Screenshots and recent-app previews are blocked while the setting is enabled.

If device security is removed or unavailable, the app stays locked. Use **Open Android
Security settings** to restore a device PIN, pattern, or password, then return and
authenticate. The app does not silently switch the setting off.

Notification previews and launcher conversation labels are separate privacy boundaries.
Inline notification replies are disabled whenever app lock is enabled, including stale
reply actions: open and unlock the app to reply. This is not encryption of decrypted
memory, protection against a rooted device, or a server-side permission change;
already-running agent work and opted-in background connections can continue.

## Profile lock

**Profiles → ⋮ on the active profile → Lock to this profile** keeps a shared device
(for example, a family device) on one Hermes profile. Set a 4–8 digit PIN; only a salted
hash is stored.

While locked, the sidebar shows only Chat, History, Projects, and Settings. Settings keeps
Appearance, Language, Chat, Behavior, and About. Profiles, server connections, sign-in,
credentials, the Vault, integrations, and agent configuration are unavailable from every
entry point. In Chat, session-only changes (`/model`, `/reasoning`, `/fast`) still work;
global changes and commands that change the agent or server (for example `/config`,
`/tools`, `/skills`, `/cron`, `/profile`, `/update`) are refused.

**Settings → Turn off lock** asks for the PIN. Five wrong PINs start a 30-second wait.
If the PIN is lost, or the lock settings cannot be read, the app stays locked; clear the
app data to remove it. This is a local restriction in Hermes Mobile, not a server-side
permission: restrict the profile's agent tools separately, and other clients are not affected.
