# DXWeb and DXWeb Admin: modernisation plan

Scope: `dxweb/` (DXWeb, user-facing, currently 4.0.6) and `dxweb-admin/`
(DXWeb Admin, supervision, currently 2.0.19).

The goal is to make both easier to manage, configure, use and document
without weakening the existing trust model or forcing a rewrite.

Status: Phase 0 is implemented. Version metadata, security headers,
vendored browser assets, the configuration schema and checker, `dxwebctl`,
`/readyz`, ESLint plus Playwright smoke tests, the installer and the first
documentation set are in the tree. Phases 1 to 5 remain open.

---

## 1. Where they stand

Good foundations already in place:

- No framework and no runtime build step. The browser apps are plain HTML,
  CSS and JavaScript served by Mojolicious::Lite.
- Dark/light/auto themes, per-user font and zoom controls, reduced-motion
  support, dialogs with labels and `aria-*` attributes.
- Version-aware asset URLs: `app.pl` rewrites `?v=` and the footer from
  `dxweb/VERSION`, so cache busting works even though the source comments
  are stale.
- A real installer: `dxweb-manager.pl` plans, applies, rolls back and
  reports status; `dxweb-menu.pl` is the guided interface. The top-level
  `install.sh` can install the node and the web components in one run.
- Browser assets (ECharts and xterm.js) are vendored, so the admin UI works
  without a CDN.
- Bounded queues, per-IP admission limits, Turnstile support, session and
  metrics policy files, `/healthz`.
- Long, careful manuals: `INSTALL_DXWEB.en/es`, `README_DXWeb`,
  `README_DXReg.en/es`, `WebCluster_DXSpider_Protocol`.

The weak points are maintainability and discoverability, not features.

| Area | Current issue |
|---|---|
| Frontend code | `dxweb/public/app.js` is 858 lines, `dxweb-admin/admin/admin.js` is 1870 lines, both single-file with dense one-line HTML and CSS embedded in `index.html` |
| Duplication | Theme, WebSocket reconnect, login dialogs, filter builder, spot table, zoom controls and Turnstile code exist twice |
| Testing | ESLint, a Node syntax gate and three Playwright smoke tests exist. There are still no unit tests for the filter parser and no browser coverage of the admin panels |
| Configuration | 30+ environment variables across two services, plus `config.pl`, `turnstile.json`, `dxweb-session-policy.json`, `dxweb-metrics-policy.json`. The new `dxweb.conf` schema covers the common values |
| Operations | `dxwebctl` covers status, check, logs, start/stop and config. Prometheus metrics, structured logs and alert rules remain open |
| HTTP hardening | Done: CSP, frame denial, nosniff, referrer policy, permissions policy and static cache policy |
| UX | Dense tab bars, no command palette or keyboard shortcuts, no notifications for matching spots, no mobile-first spot layout, limited onboarding |
| Docs | Thorough but monolithic. No 10-minute quickstart, no config reference table, no symptom-based troubleshooting, no UI screenshots or in-app help |

---

## 2. Principles

1. Keep the no-build default. Native ES modules work everywhere the
   browsers in use support WebSockets. A bundler can be optional later,
   not required to run a node.
2. Keep Perl authoritative. JavaScript is presentation and input; all
   validation, privilege checks and protocol work stay in Perl.
3. Preserve the trust boundary. `#WEB-n` stays privilege 0; admin stays a
   separate server-authorised path.
4. Make the safe path the easy path. Defaults should be secure, and the
   installer should refuse ambiguous deployments rather than guess.
5. Document once. One canonical document per topic, with translations
   linked rather than duplicated.

---

## 3. Frontend modernisation without a rewrite

### 3.1 Split into modules

Replace the two monoliths with native ES modules, loaded with
`<script type="module" src="./app.js">`:

```
dxweb/public/
  app.js                entry: wiring only
  js/ws.js              connect, reconnect, request/response correlation
  js/state.js           session, tab, storage keys
  js/spots.js           table, sorting, filters, formatting, export
  js/filters.js         visual filter builder and parser
  js/console.js         command input, history, output
  js/dialogs.js         login, register, profile, spot, notices
  js/theme.js           auto/dark/light
  js/notify.js          notification permission and dispatch
  js/i18n.js            string lookup and language switch
  js/util.js            escape, format, storage helpers
dxweb-admin/admin/
  admin.js              entry
  js/...                same shape, supervision-specific modules
shared/
  web-common/*.js       WS base, theme, formatting, Turnstile, version badge
```

Both applications import the same `shared/web-common` files. The current
`index.html` files become small skeletons; the giant one-line markup moves
into template functions or `<template>` elements.

Benefits: testable units, no duplicated Turnstile/theme/reconnect logic,
smaller diffs, easier review.

### 3.2 One version source

- Keep `dxweb/VERSION` and `dxweb-admin/VERSION` as the only version
  numbers.
- Delete stale version strings from source comments.
- Serve `/version.json` with `{name, version, build, git}` from each app.
- Show that value in the footer and About dialog.
- Use `?v=<version>` rewriting for CSS and JS, which `app.pl` already does.

### 3.3 Shared design tokens and components

- Move colors, spacing, radii, typography and shadows into a single
  `shared/web-common/tokens.css` with CSS custom properties.
- Keep the existing visual language; unify button, table, dialog, badge and
  toolbar styles between DXWeb and Admin.
- Add skeleton loaders for tables and charts, and toast notifications for
  action results instead of inline text in random places.

### 3.4 Optional production build

Add a `package.json` with scripts only:

```
npm run lint      eslint + prettier --check
npm run test      vitest for pure functions (filter parser, formatting)
npm run e2e       playwright smoke tests against a fixture app
npm run build     esbuild bundle + minify (optional artifact)
```

The Perl app continues to serve the unbundled modules if no build is
present. A bundled `dist/` is an optimisation, not a requirement.

### 3.5 HTTP hardening and caching

Implemented in `dxweb/lib/DXWeb/HTTP.pm`, installed by both applications
with an `after_dispatch` hook. The policy currently allows:

- `Content-Security-Policy: default-src 'self'; script-src 'self';
  style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src
  'self' ws: wss:; frame-ancestors 'none'; base-uri 'none'`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: same-origin`
- `Permissions-Policy: geolocation=(), camera=(), microphone=()`
- `Cache-Control: no-store` for JSON endpoints, long cache for versioned
  static assets.

Verify with `dxweb/tools/check_http_surface.sh`, which should grow checks
for headers and CSP violations.

### 3.6 Progressive web app

- `manifest.webmanifest` with name, icons, theme color and display mode.
- Service worker that caches the shell and versioned assets, never API
  responses.
- `Notification` API for new spots that match the user's filter, with an
  explicit opt-in and a per-filter toggle. This is the single biggest
  usability win for operators who keep the page in a background tab.

---

## 4. Configuration that explains itself

### 4.1 One file, clear precedence

Introduce `local_data/dxweb.conf` (JSON, parsed with `Mojo::JSON`, no new
dependency) for both services:

```json
{
  "dxspider": { "host": "127.0.0.1", "port": 27754 },
  "dxweb":    { "host": "0.0.0.0", "port": 7380, "scheme": "http" },
  "admin":    { "host": "0.0.0.0", "port": 7381, "scheme": "http" },
  "tls":      { "cert": "/etc/ssl/...", "key": "/etc/ssl/..." },
  "reverse_proxy": { "enabled": false, "trusted_peers": ["127.0.0.1"] },
  "turnstile": { "enabled": false, "site_key": "", "secret_key": "" },
  "limits":   { "max_ws_clients": 2000, "ws_per_ip": 12 }
}
```

Precedence: command line, then environment, then this file, then built-in
defaults. Environment variables keep working for systemd compatibility.

### 4.2 Validation and inspection

Extend `dxweb-manager.pl`:

```
--action config --check            validate paths, ports, TLS, keys, DXS reachability
--action config --print-effective output the resolved configuration with sources
--action config --set k=v          update one key atomically
--action config --diff             compare file, environment and running units
```

Startup should fail with a single clear message listing every problem, not
the first one. Example: "DXWEB_TLS_CERT is set but the file is unreadable;
DXS_PORT 27754 is not listening on 127.0.0.1".

### 4.3 Systemd EnvironmentFile

The manager should write `/etc/default/dxweb` and
`/etc/default/dxweb-admin` and reference them from the units. This removes
long `Environment=` blocks, makes `systemctl edit` practical and keeps
secrets out of unit files.

### 4.4 Configuration in the UI

- A read-only "Configuration" page in DXWeb Admin: effective values, source
  (file/env/default), secrets redacted, and a "Test" button per section.
- A first-run setup wizard: node connection test, public URL, TLS mode,
  Turnstile keys, then "write config and restart" with a plan preview.
- Never let the browser write arbitrary config. The wizard sends a
  structured request, and the server validates and writes atomically.

---

## 5. Management that fits real operations

### 5.1 One CLI

Provide `dxweb/bin/dxwebctl` (thin wrapper over the manager) with:

```
dxwebctl status [--json]
dxwebctl check
dxwebctl start|stop|restart [dxweb|admin|both]
dxwebctl logs [dxweb|admin] [-f] [--since 1h]
dxwebctl config show|check|set
dxwebctl backup|restore [dir]
dxwebctl update-check
dxwebctl version
```

Every command returns machine-readable `--json` output for scripts and
monitoring. Keep `dxweb-menu.pl` as the guided path for sysops who prefer
prompts.

### 5.2 Health and metrics

- `/healthz` returns JSON: status, version, uptime, DXS connection state,
  WebSocket client count, queue depth, last error.
- `/readyz` for load balancers: returns 200 only when the DXSpider link is
  authenticated.
- `/metrics` in Prometheus text format: clients, auth failures, queue
  depth, spots per minute, command latency, reconnects.
- Add `dxweb/tools/check_health.sh` for cron or systemd timers.

### 5.3 Logs

- One line per event, JSON optional: timestamp, level, component, client
  id, call, message.
- Log to stdout, let journald collect it. Add `SyslogIdentifier`.
- Rotate any file logs the admin app writes.
- Include a request id that ties a browser action to the DXSpider command.

### 5.4 Packaging and systemd hardening

- Ship a container image and a `docker-compose.yml` for evaluation, with
  the same config file mounted read-only.
- Harden units: `NoNewPrivileges=true`, `PrivateTmp=true`,
  `ProtectSystem=strict`, `ProtectHome=read-only`, `ReadWritePaths` only
  for `local_data`, `RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX`,
  `SystemCallFilter=@system-service`.
- Keep the SSH terminal feature off by default and require an explicit
  config flag plus a confirmation in the UI.

### 5.5 Upgrades

- `dxwebctl update-check` compares `VERSION` and the installed service
  state, and reports whether a restart is needed.
- The admin Overview should show code version, running version and whether
  a restart is pending, which it partly does already.
- A post-update self-check runs the existing `dxweb/tools/selftest.pl` and
  reports pass/fail in the UI.

---

## 6. User-facing improvements (DXWeb)

Prioritised by operator value:

1. Command palette (`Ctrl+K`): jump to a tab, run a command, load a saved
   view. This replaces hunting through the tab bar.
2. Keyboard shortcuts: `/` focus filter, `g s` spots, `g c` console,
   `Esc` close dialog, `?` shortcut sheet. Discoverable in a help dialog.
3. Spot detail popover: DXCC, CQ/ITU zone, distance and bearing from the
   user locator, QRZ link, "spot again", "filter this call/band".
4. Notifications for filter matches with a per-filter toggle, plus a badge
   on the tab title.
5. Mobile layout: spots as cards with the essentials (freq, call, comment,
   time), sticky filter bar, larger tap targets. Keep the table for wide
   screens.
6. Saved views: named spot filters that persist per callsign, matching what
   Admin already has.
7. Onboarding: a three-step tour on first login (spots, filters, console),
   skippable and never shown again.
8. Account page: registration status, SSIDs, session list with "disconnect
   other sessions", password change (exists), password reset request.
9. Better empty and error states: "no spots match this view", "DXSpider
   link lost, retrying in 3 s", with a retry button.
10. Accessibility pass: axe-core in CI, full keyboard operation, visible
    focus, 200% zoom, throttled `aria-live` for the spot feed so screen
    readers are not flooded.

---

## 7. Admin-facing improvements (DXWeb Admin)

1. Navigation by task, not by data source: Overview, Users, Network,
   Traffic, Diagnostics, Maintenance. Keep the detailed panels but group
   them, and remember the last section.
2. Global search over peers, callsigns, PC types, log lines and settings.
3. Guided diagnostics: "users cannot connect" runs the specific checks
   (listener, DXS link, bad IP list, maxconnect, registration) and reports
   findings instead of making the operator read ten panels.
4. Alert rules with thresholds and a notification channel (email,
   Telegram, webhook) for peers down, queue saturation, auth failures,
   disk usage.
5. Audit log of admin actions: who changed what, when, with before/after
   values. The maintenance actions already confirm; persist the trail.
6. Safer terminal: session recording, idle timeout, explicit banner,
   optional command allowlist.
7. Export: CSV/JSON for registrations, peers, traffic and history, plus a
   printable daily report.
8. Configuration page and setup wizard as described in section 4.4.

---

## 8. Documentation that answers questions

Replace the single long manuals with a small docs set, one topic each:

| Document | Contents |
|---|---|
| `docs/dxweb/QUICKSTART.md` | 10-minute install: prerequisites, one command, verification, first login |
| `docs/dxweb/CONFIGURATION.md` | Every key and environment variable, default, scope, security note. Generated from the schema so it cannot drift |
| `docs/dxweb/OPERATIONS.md` | Start/stop, logs, backups, upgrades, TLS renewal, Turnstile rotation |
| `docs/dxweb/TROUBLESHOOTING.md` | Symptom to cause to fix table: blank page, 502, WS 403, login loop, registration mail not sent, terminal disabled |
| `docs/dxweb/UI-GUIDE.md` | Annotated screenshots of each tab, filters, registration, admin sections |
| `docs/dxweb/PROTOCOL.md` | JSON message reference: type, direction, fields, errors, examples. Merge the useful parts of `PROTOCOL.txt`, `PROTOCOL-v2.txt` and the WebCluster spec |
| `docs/dxweb/DEVELOPMENT.md` | Module layout, how to add a panel, how to add a command, test commands, coding style |
| `docs/dxweb/CHANGELOG.md` | User-visible changes per version, separate from the DXSpider `Changes` |

Practical steps:

- Add in-app help: a `?` drawer with context-specific text and a link to
  the matching docs page. Reuse the same text in both places.
- Add a keyboard shortcut sheet generated from the shortcut registry.
- Keep English canonical, keep Spanish as a translation with a visible
  "last synced" date. Do not let two full manuals drift independently.
- Publish the same Markdown as a static docs page served at `/docs` by
  DXWeb itself, so it is available offline on the node.

---

## 9. Phased plan

| Phase | Deliverables | Effort | Risk |
|---|---|---|---|
| 0. Baseline (this week) | Version cleanup, ESLint/Prettier, Playwright smoke test for login and spots, security headers, `docs/dxweb/QUICKSTART.md` + `TROUBLESHOOTING.md` | 3 to 5 days | Low |
| 1. Structure | ES module split, shared `web-common`, design tokens, remove duplication, unit tests for filter parser and formatting | 1 to 2 weeks | Medium, mechanical |
| 2. Config and ops | `dxweb.conf` schema, `--check` and `--print-effective`, EnvironmentFile, `dxwebctl`, `/healthz` JSON, `/metrics`, JSON logs | 1 to 2 weeks | Medium |
| 3. UX | Command palette, shortcuts, spot popover, notifications, saved views, mobile cards, onboarding, account page | 2 to 3 weeks | Medium |
| 4. Admin | Task-based navigation, global search, guided diagnostics, audit log, alert rules, config page, setup wizard | 2 to 3 weeks | Medium |
| 5. Docs and packaging | Full docs set with screenshots, protocol reference, container image, systemd hardening | 1 to 2 weeks | Low |

Recommended order: 0, then 1, then 2. Phases 3 and 4 can run in parallel
once the module split lands, because they touch different files.

---

## 10. First sprint, concrete

1. Fix version metadata: remove stale comments, add `/version.json` to both
   apps, show it in the footer.
2. Add security headers in both `before_dispatch` hooks and extend
   `check_http_surface.sh` to assert them.
3. Add `package.json` with ESLint, Prettier and a Playwright smoke test
   (login, spots render, filter save) run against a fixture app.
4. Extract `shared/web-common/theme.js`, `ws.js`, `format.js`, `turnstile.js`
   and use them from both apps.
5. Add a config schema module and `dxweb-manager.pl --action config
   --check|--print-effective`.
6. Write `docs/dxweb/QUICKSTART.md` and `docs/dxweb/TROUBLESHOOTING.md`,
   link them from `README_DXWeb` and the in-app help dialog.
7. Add `dxwebctl status --json` and `/readyz`.
8. Add a `Ctrl+K` palette skeleton wired to tabs and a command input.

Items 1, 2, 6 and 7 are independent and safe to land first. Item 4 is the
gate for everything else.

---

## 11. Anti-goals

- Do not rewrite in React/Vue for its own sake. The current UI works, the
  maintainer is a Perl shop, and a framework adds a build chain and a
  second dependency ecosystem for no user-visible benefit.
- Do not move privilege or protocol decisions into the browser.
- Do not merge DXWeb and DXWeb Admin into one process. Their separation is
  a security boundary, not an accident.
- Do not make the web apps require a database. They should keep working
  with files and the DXSpider link.
- Do not add a mandatory npm install to the deployment path.

---

## 12. How to measure success

- Time to first working install on a clean VM (target: under 15 minutes).
- Number of support questions about configuration and blank pages.
- Lighthouse: performance above 90, accessibility above 95, best
  practices above 95, on desktop and mobile.
- Zero CSP violations in the smoke tests.
- All admin actions findable in two clicks or one search.
- Docs: every configuration key appears in `CONFIGURATION.md`, every
  troubleshooting entry has a reproducible symptom.
