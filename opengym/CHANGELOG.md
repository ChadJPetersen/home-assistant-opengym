# Changelog

All notable changes to the **Home Assistant app wrapper** are recorded here, newest first. This is not the upstream openGym release history; see [openGym releases](https://github.com/DuarteSantos8/openGym/releases) for its own changelog.

Versions are `<openGym upstream version>-<Home Assistant wrapper revision>`. Revisions may contain application features, Home Assistant integration updates, or packaging fixes. Entries describe repository changes; production behavior still depends on Home Assistant and browser versions. Historical entries below summarize the commits made while the wrapper was first developed.

## 1.4.7-0 — 2027-01-01

### Updated
- Upgrade the pinned API and web images from openGym 1.4.5 to [1.4.7](https://github.com/DuarteSantos8/openGym/releases/tag/v1.4.7), including [1.4.6](https://github.com/DuarteSantos8/openGym/releases/tag/v1.4.6) fixes. Highlights include training-max progression, updating routines after completed workouts, logging previous workouts, and improvements to watch connections and synchronization.
- Treat a requested container shutdown as a normal exit, allowing the upstream API's new graceful shutdown handler to complete.

### Home Assistant compatibility
- CI now builds the upstream version declared in build.yaml rather than an outdated override. Startup and shutdown smoke tests exercise the reduced Linux capability set rolling out with Home Assistant Supervisor 2026.12. No additional privileges are requested.
- The existing relative Ingress paths, disabled-by-default mobile port, upload limits, and persistent data location are unchanged. The app does not use the new Ingress prefix header to construct URLs.
- Back up the app before updating and update the paired phone app to 1.4.7. Original fēnix 5S and optional AI/MCP features are not newly verified or enabled by this wrapper.

## 1.4.5-0 — 2026-11-30

### Updated
- Pin the API and web images to [openGym 1.4.5](https://github.com/DuarteSantos8/openGym/releases/tag/v1.4.5), including upstream account-switching sync and media security fixes, redesigned watch integration, timed workouts and Coach improvements.
- Match upstream's 112 MiB nginx media request limit (100 MB default video limit) on both Ingress and the mobile API. The regular API request limit remains 5 MiB; storage quota settings are unchanged. Updated example reverse proxies and documentation.

### Compatibility
- Back up the app before updating. Persistent storage remains at `/data/opengym`; upstream may migrate data on startup.
- Update the phone app to 1.4.5 for official Garmin connectivity. Official support for the original fēnix 5S and compatibility of the separate experimental Garmin project are not verified.
- Upstream now restricts the admin dashboard to counts by default. The wrapper does not opt into `ADMIN_DATA_VIEW`, trainers, library, OIDC, Strava or remote MCP; exposing/configuring those optional services is outside this upgrade.
- Existing external proxy configurations may need a manual change from 48m to 112m for larger video uploads.

## 1.4.4-0 — 2026-11-09

### Updated
- Upgraded the pinned upstream API and web images from openGym **1.4.3** to **1.4.4**, enabling the upstream `/api/watch/*` authenticated watch relay, including one-time pairing and durable `setDone` events.
- The watch relay can be reached through the same opt-in HTTPS API proxy route already used by mobile clients; **no new open host port** is needed.
- Added documentation for pairing an experimental Garmin fēnix 5S Connect IQ app through OpenGym's existing watch mailbox.

### Compatibility
- **Back up the Home Assistant app before updating.** Existing persistent data stays under `/data/opengym`; the updated upstream application may migrate its own data on startup.
- The official Android openGym app must also run a compatible release (1.4.4 or later) to consume watch events. Its WebView processes the queue while active; backgrounded/locked Android may not update until reopened.
- The separate Garmin project remains experimental, uncompiled against real fēnix 5S device files.

## 1.4.3-8 — 2026-10-27

### Changed
- Improved the Home Assistant Network port description for the optional official-phone API to make its HTTP/HTTPS and authentication limitations explicit.
- Added a ready-to-edit external nginx HTTPS virtual-host configuration, with step-by-step instructions to test and reload nginx safely.
- Added NGINX Proxy Manager instructions, endpoint verification, and guidance for preserving the existing Home Assistant virtual host.
- CI now validates the external nginx example syntax as well as the app's own nginx configuration.

## 1.4.3-7 — 2026-10-27

### Added
- Opt-in, disabled-by-default mobile API port `8100/tcp` to pair the official openGym Android/iOS app with the **same** Home Assistant-hosted profile, workouts and AI Coach.
- API-only nginx listener serves `/api/*` through the existing backend, including one-time pairing, synchronization and custom-exercise media; all non-API paths return 404.
- Mobile pairing, HTTPS reverse proxy, private VPN and Android Health Connect/Google Fit setup documentation.
- Startup smoke tests verify the mobile endpoint, blocked frontend and Android WebView CORS preflight.

### Security
- The new host port maps to `null` (disabled) by default and is **not** protected by Home Assistant Ingress authentication.
- If explicitly enabled, openGym handles pairing codes and bearer tokens; TLS must be provided by a trusted external proxy. Do not forward plain HTTP TCP 8100 directly to the public internet.

## 1.4.3-6 — 2026-10-27

### Fixed
- Replaced invalid/corrupted openGym icon and logo files with verified PNG images generated from the official openGym barbell artwork; fixes missing branding in Home Assistant's installed-app list.
- Added a reproducible branding-generation script and PNG decode tests in CI, so malformed artwork fails validation before deployment.
- Documented how to refresh app repository metadata and the Home Assistant browser cache to pick up corrected branding.

## 1.4.3-5 — 2026-10-27

### Fixed
- Fixed Supervisor image builds failing with `/bin/ash: npm: not found` when Home Assistant uses its own `ghcr.io/home-assistant/base:latest` image.
- Explicitly install both Node.js (for the openGym API and MQTT sensor bridge) and npm (for the pinned MQTT client) in the final image.

### Changed
- Align `build.yaml`, the Dockerfile fallback, and GitHub Actions build tests with the Home Assistant Supervisor base image rather than a Node.js base image.
- Verify Node.js and npm availability during the Docker build so this failure is caught before publication.

