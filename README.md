# openGym for Home Assistant

Self-host [openGym](https://github.com/DuarteSantos8/openGym) inside Home Assistant using **Ingress**. Run the web UI and Node.js API inside one Supervisor-managed app, with no published host port by default.

> **Status:** Experimental. This is an independently maintained Home Assistant wrapper, not an official openGym or Home Assistant app.

> **AI-assisted project:** The code, workflows, configuration, and documentation in this repository have been substantially written with AI assistance. AI-generated changes may contain mistakes, security issues, or incompatibilities even when automated tests pass. Review the source and validate it on your own Home Assistant installation before relying on it. This is an independent community wrapper, not an official openGym or Home Assistant product.


**Release notes:** [openGym Home Assistant app changelog](opengym/CHANGELOG.md) · [Upstream openGym releases](https://github.com/DuarteSantos8/openGym/releases)

## Garmin fēnix 5S watch integration (experimental)

This wrapper now pins **upstream openGym 1.4.5**, which includes official Garmin connectivity for supported devices. Update your phone app to 1.4.5 and check the [official Garmin app](https://github.com/DuarteSantos8/openGym/releases/tag/v1.4.5) before using the experimental project. Support for the original fēnix 5S is not confirmed. The upstream release also retains watch-relay code. The separate [openGym Remote for Garmin project](https://github.com/ChadJPetersen/opengym-garmin) can use those endpoints directly to submit actual workout set-completion events—without a demo service, a new exposed port, or credentials for Home Assistant.

For the experimental project, whose pairing instructions below were written for 1.4.4 and have not been verified with 1.4.5, first back up and update this Home Assistant app, then connect the official Android openGym app to your self-hosted server. In signed-in openGym go to **Settings → Zepp OS watch → Pair a watch** and enter that one-time code in the Garmin Connect IQ app settings together with your existing HTTPS OpenGym mobile URL (`https://YOUR_HA_DOMAIN/opengym`). The watch uses OpenGym's generic watch mailbox; it is not a Zepp device. With the phone locked, queued events may not be applied until openGym is foregrounded again.

The Garmin watch application is experimental and has **not yet been compiled or tested on the original fēnix 5S**. See its [README](https://github.com/ChadJPetersen/opengym-garmin/blob/main/README.md) before sideloading.

## Features

- Home Assistant Ingress sidebar panel (automatic subpath routing, no dedicated hostname)
- Disabled-by-default API-only port for connecting the official Android/iOS app to the same server and workout history
- Single container bundling pinned upstream API, web UI and exercise media
- Workout history, custom exercise media, progress photos and accounts preserved in `/data/opengym` and covered by Home Assistant cold backups
- Password sign-in with best-effort passkey/WebAuthn support when Home Assistant uses HTTPS (iframe/browser restrictions may still apply)
- AI Coach via OpenAI, Gemini, Anthropic and OpenAI-compatible/Ollama providers using upstream's standard API image (additional Codex/Claude agent executables are **not** bundled)
- First-account admin, configurable guest mode, session lifetime, upload quota and AI kill switch
- Health checks, restricted Ingress listener, CI validation, build smoke test and upstream release monitoring

## Official mobile app pairing and Google Fit sync

Starting with **openGym wrapper 1.4.3-7**, the official openGym Android/iOS app
can pair with this Home Assistant-hosted server through an optional API-only
listener on port **8100**. This synchronizes workouts and profiles between
the phone and the existing Ingress site. On Android, the official app can
export supported workout data to **Health Connect**, which Google Fit can
read with appropriate permissions. The Home Assistant container itself does
not sync with Google Fit.

**The mobile API host port is off by default.** You must explicitly enable
`8100/tcp` in **Settings → Apps → openGym → Configuration → Network**,
and connect it through a trusted **HTTPS reverse proxy** or **private VPN**.
The separate API is *not* protected by Home Assistant login and must never be
directly forwarded as plain HTTP to the internet.

**Using the Home Assistant NGINX SSL proxy app (the same proxy as OrcaSlicer)?**
You can use a simple **`/opengym` path** on your existing Home Assistant
HTTPS domain. It directly reaches the openGym app on Home Assistant's private
Supervisor network and **does not need port 8100 published to the host**.
Copy [`nginx_proxy_default_opengym.conf`](examples/nginx/home-assistant-ssl-proxy/nginx_proxy_default_opengym.conf)
to `/share/nginx_proxy_default_opengym.conf` in Home Assistant, leave
`customize.default: nginx_proxy_default*.conf` enabled, and restart the
NGINX SSL proxy app. Use `https://YOUR_HA_DOMAIN/opengym` as the phone
app's server URL. See the [dedicated Home Assistant nginx instructions](docs/HOME_ASSISTANT_NGINX_SSL_PROXY.md).

**If you instead use a separate Linux/nginx or NGINX Proxy Manager deployment:**
[external nginx HTTPS vhost example](examples/nginx/opengym-mobile.conf.example)
and [separate-hostname setup guide](opengym/MOBILE_ACCESS.md).

[Step-by-step nginx, NGINX Proxy Manager, one-time phone pairing and Health Connect instructions](opengym/MOBILE_ACCESS.md).

## Direct, bookmarkable URL

With Home Assistant **Ingress**, openGym has a stable **Home Assistant frontend launcher URL** (rather than an independently exposed web port):

```text
https://YOUR-HOME-ASSISTANT/hassio/ingress/YOUR_FULL_ADDON_SLUG
```

**Find your actual link:** Open **Settings → Apps → openGym → Open Web UI**, then copy and bookmark the browser URL. The full app slug is assigned by Home Assistant and usually ends in `_opengym` (the prefix is repository-specific). If the app's **Show in sidebar** setting is enabled, you can also open its sidebar entry and bookmark that address; Home Assistant may show a different, equivalent frontend route. You can bookmark either launcher or add it to your phone's home screen.

This is an authenticated **Home Assistant page**, not a permanent public API URL. Do **not** bookmark `/api/hassio_ingress/<token>/`; that is a session-specific backend URL. No additional nginx entry, port mapping, `webui`, subpath rewrite or separate openGym hostname is necessary **for the Ingress browser UI**. Home Assistant login is still required, and openGym accounts remain separate.

## Build failure: `npm: not found`

Versions through `1.4.3-4` could fail to install or update on Home Assistant Supervisor with `/bin/ash: npm: not found`. Supervisor uses the Home Assistant base image, whereas earlier repository builds used a Node base image. Version `1.4.3-5` installs Node.js and npm explicitly and tests against the same base Supervisor uses.

**Recovery:** In Home Assistant, open **Settings → Apps → App Store → ⋮ → Check for updates**, then install/update to `1.4.3-5`. You do not need to change your nginx configuration, restart Home Assistant, or uninstall the existing app. If the build fails again, inspect **Settings → System → Logs → Supervisor** and share the new `ERROR` and `Dockerfile` lines.

## Force Home Assistant to check for an update

Each deployable app update is documented in the [wrapper changelog](opengym/CHANGELOG.md). App-version changes and release notes are enforced by CI on pull requests and pushes.


1. Make sure this repository has a higher `opengym/config.yaml` `version` than your installed release. Updates to `main` *without* a version increase will **not** cause Home Assistant to advertise a new app update.
2. In Home Assistant open **Settings → Apps → App Store → ⋮ → Check for updates** (sometimes called **Reload**).
3. Open the installed **openGym** app, choose **Update** when offered, and allow Home Assistant to install the newer app image.
4. If Home Assistant still displays the old version, refresh the browser; a stale update entity may need a few minutes to synchronize with Supervisor.
5. Before testing a major upgrade, make a Home Assistant **backup of openGym** so your account and workout history can be restored.

A plain **Restart** restarts your already-installed image; it does **not** rebuild the app from current GitHub source. Deleting/reinstalling is unnecessary for routine version updates and could risk losing data if you remove the app's persistent storage.

## Install

1. Home Assistant **Settings → Apps → App Store → ⋮ → Repositories**: add `https://github.com/ChadJPetersen/home-assistant-opengym`.
2. Install **openGym**, then set **origin** to the **exact origin** (scheme, host and optional port) you use to open Home Assistant, e.g. `https://ha.example.com` or `http://homeassistant.local:8123`. Do **not** add a path or trailing slash.
3. Start openGym. Under **Open Web UI**, create your account **first**: the first account becomes the openGym admin.
4. In Settings → Account → Admin dashboard, configure AI Coach (optional).

For full installation, troubleshooting and security considerations see [DOCS.md](opengym/DOCS.md).


## Home Assistant workout sensors (optional)

The app can publish **MQTT-discovered Home Assistant sensor entities** from your saved openGym workout history. Sensors are **off by default**: your personal training data is not automatically shared with Home Assistant.

**Requires:** a working MQTT broker (for example, the Mosquitto Broker Home Assistant app) and the Home Assistant **MQTT integration** configured under **Settings → Devices & services**. Supervisor supplies broker connection details to openGym automatically: no MQTT passwords need to be entered in openGym options. This works entirely inside your local Home Assistant environment; it does not expose the openGym API.

In the openGym app's Configuration tab, set:

```yaml
home_assistant_sensors: true
ha_include_bodyweight: false  # separate, sensitive-data opt-in
ha_timezone: "America/Denver" # set to your actual IANA timezone
ha_poll_seconds: 120
```

After saving and restarting the app, look for **one openGym MQTT device per active account**, such as **openGym · Vivien** and **openGym · Guest**, under **Settings → Devices & services → MQTT**. Each device has its own entities:

| Entity | What it reports |
| --- | --- |
| Total workouts | Number of completed sessions in saved history |
| Workouts (7 days) | Completed sessions during the most recent 7 local calendar days, including today |
| Completed work sets (7 days) | Completed sets (warm-ups excluded); each per-side row counts once |
| Workout completed today | Binary sensor: on when a completed session is logged for the current local date |
| Last workout date | Latest completed workout's local date |
| Days since last workout | Calendar days since the latest completed session |
| Last workout duration | Minutes between the saved start/end timestamps, when available |
| Saved routines | Number of stored routines |
| Latest body weight | **Optional**; requires `ha_include_bodyweight: true` and a saved weight in kg or lb |

The bridge automatically creates **separate entities for every active openGym profile**; it never combines users’ workout data. Only enable this with the consent of everyone on the openGym server. MQTT device names include each openGym profile name, while MQTT topics use anonymized, stable identifiers. Exercise notes, account credentials, photo/media contents, individual exercise names, and raw sets are not published.

**Privacy warning:** MQTT retains each sensor's last value, and Home Assistant Recorder may preserve historical values. Enable this only on a trusted Home Assistant instance with a trusted MQTT broker. Even workout counts can reveal activity patterns; body weight is deliberately off by default. Turning off `home_assistant_sensors` and restarting the app attempts to remove its retained MQTT discovery/state messages. Home Assistant's already-recorded history is **not deleted**. To remove historic data, use Home Assistant's Recorder/purge procedures separately.

Without a broker, workout tracking and the AI Coach still work normally; the optional sensors simply don't become available. The bridge retries the broker and logs its connectivity status. For details and troubleshooting, see [Sensor documentation](opengym/DOCS.md#home-assistant-workout-sensors).

## nginx and reverse-proxy setup

**For a normal Home Assistant app install, no nginx changes are needed.** This app uses Home Assistant **Ingress**: Supervisor serves openGym under Home Assistant's session-specific `/api/hassio_ingress/…/` path and routes it internally to nginx on port **8099**. You do **not** need to:

- create an nginx location for `/opengym`, `/gym` or `/api/hassio_ingress`;
- expose, port-forward or reverse-proxy the openGym container's **Ingress** port 8099;
- modify Home Assistant's built-in nginx routing, or set an openGym `BASE_PATH`.

Set `origin` to your Home Assistant **browser origin** (e.g. `https://ha.example.com`, **without** a path or trailing slash), not the Ingress URL.

### If Home Assistant itself is already behind nginx / NGINX Proxy Manager

Keep proxying the **entire Home Assistant site** to Home Assistant's port **8123**. Your existing proxy must:

1. **Preserve the full request path** and query string, including `/api/hassio_ingress/…`. Do not strip or rewrite Ingress URLs.
2. **Support WebSockets** (HTTP/1.1, `Upgrade` and `Connection` headers).
3. **Forward the original Host and HTTPS scheme** via `Host` and `X-Forwarded-Proto`.
4. **Allow large request bodies** if you upload custom exercise videos/photos. `client_max_body_size 112m;` is a practical setting (openGym 1.4.5's default video limit is 100 MB). Home Assistant Ingress streaming is enabled in the app.

In Home Assistant's **Settings → System → Network → HTTP server**, configure **Trust X-Forwarded-For** and **Trusted proxies** for your actual reverse-proxy IP/address if you're using a traditional reverse proxy. These settings are **not** needed for Home Assistant Cloud/Nabu Casa alone. Do not trust an entire LAN unless necessary.

Example **external nginx** proxy location (inside the existing HTTPS Home Assistant `server` block):

```nginx
# Preserve the original path, including /api/hassio_ingress/...
client_max_body_size 112m;

location / {
    proxy_pass http://HOME_ASSISTANT_IP:8123;
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 300s;
}
```

Replace `HOME_ASSISTANT_IP` with the address your nginx host uses to reach Home Assistant. This snippet **does not** configure HTTPS certificates, DNS, firewalls, or a complete nginx server. Use it only if you already maintain an external nginx reverse proxy.

**NGINX Proxy Manager:** continue using the **existing Home Assistant Proxy Host** (not a new openGym host), enable **Websockets Support**, and set `client_max_body_size 112m;` in its advanced settings *if needed for uploads*.

**No external nginx?** Skip all of this section and install the app normally.

More explanation and troubleshooting: [nginx and Home Assistant Ingress](opengym/DOCS.md#nginx-and-home-assistant-ingress).

### Important limitations

Home Assistant Ingress handles authentication **to the app**, but openGym still requires its own local profile for per-person workout data and AI Coach administration. A Home Assistant user identity is not automatically mapped to an openGym account.

The app's web interface works via the Home Assistant Ingress path. **The standalone openGym Android/iOS app cannot pair using a Home Assistant Ingress URL** because the phone app has no Home Assistant session. The new opt-in mobile API listener can instead be exposed through an independently secured HTTPS reverse proxy or private VPN; see [mobile access](opengym/MOBILE_ACCESS.md).

An openGym session cookie is scoped to the Home Assistant host, so use a trusted Home Assistant origin. The required `origin` setting is a single origin: if you open Home Assistant from another hostname, origin-checked writes may fail.

This project is experimental until its complete Home Assistant Supervisor installation is tested. For source and upstream acknowledgments see [openGym](https://github.com/DuarteSantos8/openGym) (AGPL-3.0-or-later).

## Passkeys on HTTPS (experimental)

openGym supports passkeys through WebAuthn. For an attempt within Home Assistant Ingress, set `origin` to the exact **HTTPS** Home Assistant address (for example `https://ha.example.com`) and always launch openGym through that same hostname. The included nginx advertises `publickey-credentials-create=(self)` and `publickey-credentials-get=(self)` to permit same-origin WebAuthn where the browser/embedding Home Assistant frontend allows it.

This is **best-effort**, not guaranteed. Ingress is embedded in an iframe; a cross-origin frame cannot make passkeys work just by setting its own headers. Browser support and parent iframe permissions matter. Leave `password_login: true` until you have *both* registered and successfully used a passkey. Plain `http://homeassistant.local:8123` and LAN-IP HTTP generally cannot use passkeys; HTTPS or localhost is required. See [full notes](opengym/DOCS.md#passkeys-and-https).

## Monthly Home Assistant compatibility agent

A scheduled Codex agent reviews relevant Home Assistant **Supervisor, Core, and app developer documentation** on the **3rd of each month**. When it finds an actionable change, it edits a sandboxed checkout and **opens a pull request** for review; it never automatically merges or deploys. When nothing needs changing, it leaves the repo alone. The existing CI validates proposed changes and requires an app version bump plus a changelog entry whenever deployment files change.

**Required one-time setup:** In this repository open **Settings → Secrets and variables → Actions → New repository secret**, and create `OPENAI_API_KEY` with an OpenAI API platform key (this is not included with a ChatGPT subscription). Then, under **Settings → Actions → General**, permit GitHub Actions to create pull requests. Without the key, the workflow fails with a setup error instead of reporting a successful review. Without PR permission, opening a proposal PR will fail. If a bot-created PR asks for CI approval, select **Approve workflows to run** before reviewing or merging it. A completed review with no changes is reported in the workflow summary. You can manually run it under **Actions → Monthly Home Assistant compatibility agent → Run workflow**. API use may incur charges. [Workflow definition](.github/workflows/monthly-home-assistant-agent.yml).

## App branding

If openGym runs but its icon is missing from **Settings → Apps**, the earlier
`icon.png` image was malformed. Version **1.4.3-6** replaces both images with
verified PNGs. In Home Assistant go to **Settings → Apps → App Store → ⋮ →
Check for updates**, refresh the browser with **Ctrl+Shift+R** (or **Ctrl+F5**),
and revisit the installed Apps list. A container reinstall is not necessary just
to refresh branding. The artwork is generated from the official barbell glyph
using [scripts/generate_branding.py](scripts/generate_branding.py), and
GitHub Actions checks that both PNGs are readable and correctly sized.


`opengym/icon.png` and `opengym/logo.png` use the upstream openGym barbell mark from [openGym's SVG icon](https://github.com/DuarteSantos8/openGym/blob/main/frontend/resources/icon.svg). The Home Assistant app store uses these assets in its installed-app list and details page.
