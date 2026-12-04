# chrome-bridge

Sync cookies and localStorage from your Chrome into local files, on a schedule, so scripts and CLI tools can reuse your logged-in browser sessions. Optionally keeps a VPN connected and fills an SSO login page for you, so long-running jobs survive drops.

A small Chrome extension collects what a YAML config asks for and POSTs it to a Go server on `127.0.0.1`, which writes it to disk and serves it to local tools.

```
Chrome extension ──every N── GET /config ──▶ chrome-bridge (Go, 127.0.0.1:47123)
                 ──────────── POST /push ──▶   ├─ ~/.config/chrome-bridge/data/<name>.json
                                               ├─ optional per-value files (write:)
local scripts ─────────────── GET /data ───▶   └─ signed HTTP read of the same data
```

## Setup (macOS, about 10 minutes)

You need Go 1.24+ (`brew install go`) and Chrome.

**1. Build and configure**

```bash
git clone https://github.com/YashKumarVerma/chrome-bridge.git && cd chrome-bridge
mkdir -p ~/.local/bin ~/.config/chrome-bridge
go build -o ~/.local/bin/chrome-bridge .
cp config.example.yaml ~/.config/chrome-bridge/config.yaml
chmod 600 ~/.config/chrome-bridge/config.yaml
openssl rand -hex 32   # paste as `secret:` in the config; you'll enter it in the extension too
```

Edit `~/.config/chrome-bridge/config.yaml`: set `secret`, and replace the example `sources` with the sites you want (see [Example sources](#example-sources)). Delete the `vpn:` and `logins:` blocks unless you need them.

Keep the binary and config out of `~/Desktop`, `~/Documents` and `~/Downloads`: macOS privacy protection stops launchd jobs from opening files there, and the server hangs silently on start.

**2. Run it at login**

```bash
cat > ~/Library/LaunchAgents/local.chrome-bridge.plist <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>local.chrome-bridge</string>
  <key>ProgramArguments</key><array>
    <string>$HOME/.local/bin/chrome-bridge</string>
    <string>-config</string><string>$HOME/.config/chrome-bridge/config.yaml</string>
  </array>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
  <key>ThrottleInterval</key><integer>10</integer>
  <key>StandardOutPath</key><string>$HOME/Library/Logs/chrome-bridge.log</string>
  <key>StandardErrorPath</key><string>$HOME/Library/Logs/chrome-bridge.log</string>
</dict></plist>
EOF
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.chrome-bridge.plist
curl -s -o /dev/null -w '%{http_code}\n' 127.0.0.1:47123/config   # 401 = running (requests must be signed)
```

**3. Install the extension**

1. `chrome://extensions` → turn on **Developer mode** → **Load unpacked** → select the `extension/` folder of this repo.
2. Click the Chrome Bridge toolbar icon → **Settings** → paste the same `secret` → **Save**.
3. Optional: copy the extension's ID from `chrome://extensions` into `extension_id` in the config, so only your install is accepted.
4. Open each site you configured (logged in), then click **Sync now**. The popup should show each site with a recent sync and no errors.

Check: `ls ~/.config/chrome-bridge/data/` lists one `<name>.json` per source.

**Updating**

```bash
git pull && go build -o ~/.local/bin/chrome-bridge . && launchctl kickstart -k gui/$(id -u)/local.chrome-bridge
```

Then reload the extension in `chrome://extensions`. Config edits need neither: the server re-reads the YAML on every request and the extension fetches it every 30s.

Logs: `tail -f ~/Library/Logs/chrome-bridge.log`. If macOS asks whether `chrome-bridge` may access a folder, allow it; then `launchctl kickstart -k gui/$(id -u)/local.chrome-bridge`.

## Config

```yaml
listen: 127.0.0.1:47123
out_dir: ~/.config/chrome-bridge/data
extension_id: ""                  # optional: accept only this extension's id
secret: "<long random string>"    # required; enter the same value in the popup's Settings

sources:
  - name: example                 # output file name: <out_dir>/example.json
    url: https://app.example.com
    every: 5m                     # Go duration; minimum effective 30s
    cookies: [session_id]         # names, or ["*"] for all cookies for the URL
    local_storage: [auth_token]   # keys, or ["*"]; needs an open tab of the site
    write:                        # optional: write single values to their own files
      - from: cookie:session_id   # cookie:<name> or localStorage:<key>
        to: ~/.config/example/session
```

To find the right names: Chrome DevTools → Application → Cookies / Local Storage. Or start with `["*"]`, sync once, check which keys landed in the JSON, and narrow the list.

Output (`<out_dir>/<name>.json`, mode 0600):

```json
{
  "name": "example",
  "cookies": { "session_id": "..." },
  "local_storage": { "auth_token": "..." },
  "errors": [],
  "fetched_at": "2026-11-27T05:21:07+05:30"
}
```

## Example sources

**Metabase** (session cookie):

```yaml
  - name: metabase
    url: https://metabase.example.com
    every: 5m
    cookies: [metabase.SESSION]
    write:
      - from: cookie:metabase.SESSION
        to: ~/.config/metabase/session
```

Use it: `curl -H "X-Metabase-Session: $(cat ~/.config/metabase/session)" https://metabase.example.com/api/user/current`

**Slack** (cookies plus the client token in localStorage):

```yaml
  - name: slack
    url: https://app.slack.com
    every: 5m
    cookies: [d, d-s]
    local_storage: [localConfig_v2]   # xoxc token at teams.<team_id>.token
```

**Keka** (bearer token in localStorage, 24h lifetime; the domain's cookies are analytics only):

```yaml
  - name: keka
    url: https://<company>.keka.com
    every: 30m
    cookies: []
    local_storage: ["*"]              # narrow to the token key after the first sync
```

Keep a Keka tab open so localStorage can be read. Use it:

```bash
curl -H "Authorization: Bearer $TOKEN" -H "X-Requested-With: XMLHttpRequest" \
  https://<company>.keka.com/k/attendance/api/mytime/attendance/summary
```

## Reading data from scripts

From files: `~/.config/chrome-bridge/data/<name>.json` (or the `write:` targets).

Over HTTP: `GET /data` (all sources) or `GET /data/<name>`, signed like every request with the shared secret:

```bash
SECRET=...   # from your config.yaml
p=/data/keka; ts=$(date +%s)
sig=$(printf '%s\nGET\n%s\n' "$ts" "$p" | openssl dgst -sha256 -hmac "$SECRET" -hex | awk '{print $NF}')
curl -s -H "X-Chrome-Bridge-Time: $ts" -H "X-Chrome-Bridge-Sig: $sig" 127.0.0.1:47123$p
```

404 means the source isn't configured or hasn't synced yet. Check `fetched_at` before trusting a value: stale data means Chrome was closed or you were logged out.

## VPN watchdog (optional)

For VPNs that drop and need a reconnect command. Every `every`, the server requests `probe`, a URL that only answers on the VPN. After 2 failures in a row it runs `cmd` (killed after 3m), backing off 1m, 2m, 4m, up to 15m between attempts. State shows in the popup and in `/status`.

```yaml
vpn:
  probe: https://internal.example.com/health   # any HTTP response counts as up
  every: 30s
  cmd: [/bin/sh, -c, "/usr/local/bin/<vpn> down; /usr/local/bin/<vpn> up"]   # absolute paths: launchd has a minimal PATH
```

## Auto-login (optional)

If the reconnect opens an SSO page in Chrome, the extension can fill it: email, password, MFA method, then TOTP. The selectors live in `loginFiller` in `extension/background.js` and target one SSO provider's page; another provider needs its own selectors.

```yaml
logins:
  - name: sso
    match: https://login.example.com/login   # URL prefix
    keychain: chrome-bridge-sso
    # totp_seed: BASE32SEED                  # optional; otherwise read from Keychain
```

Store the credentials in macOS Keychain (each command prompts for the value, keeping it out of shell history):

```bash
security add-generic-password -U -s chrome-bridge-sso -a email -w
security add-generic-password -U -s chrome-bridge-sso -a password -w
security add-generic-password -U -s chrome-bridge-sso -a totp_seed -w   # base32 key from your authenticator setup
```

Use the `security` CLI, not Keychain Access: items it creates are readable by the server without a prompt. If a login attempt doesn't get past the code step within 20s, auto-login pauses (badge `ERR`) until you click **Sync now**, so a wrong password can't lock your account.

Storing the password and TOTP seed together makes them one factor for anyone with access to your unlocked Mac session. Decide whether that's acceptable for your account.

## Behaviour

- Sources sync when their `every` interval elapses, when a watched cookie changes (e.g. you log in again), and when you click **Sync now**.
- localStorage is only readable from an open tab of the source's origin. With no such tab, it's skipped and noted in `errors`.
- Chrome alarms fire at most every 30s, so shorter intervals behave as 30s.
- The toolbar badge shows status; hover it for details:
  - none: last sync worked (tooltip shows the time)
  - red `DOWN`: server not reachable on 127.0.0.1:47123 (tooltip shows how to start it)
  - red `KEY`: no secret set, the server rejected it, or the response wasn't signed with it
  - orange `ERR`: a push failed, a cookie is missing (logged out), localStorage couldn't be read, or auto-login is paused

## Security

- The server binds to `127.0.0.1` only.
- Requests and responses are signed with HMAC-SHA256 over a shared `secret` set in `config.yaml` and entered once in the popup's Settings. The secret itself never crosses the wire. The server rejects unsigned or stale (over 60s) requests, and the extension ignores responses that aren't signed with the secret, so another process squatting on the port can't direct what it collects.
- Any `Origin` present must be `chrome-extension://`, pinned to your install when `extension_id` is set. Rejections are logged with the reason.
- Files are written 0600. Values, credentials and codes are never logged.
- The extension holds `<all_urls>` host permission so new sources work without editing the manifest. It only collects sources from a config signed with your secret. Anything that can read your `config.yaml` has the secret and every synced session; keep it 0600 and never commit it.
- Each person runs their own server, config and secret. Don't share a config or the data folder: they hold your live sessions.

## Development

```bash
go test ./...
```
