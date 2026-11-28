# DXSpider internals (mojo branch)

Engineering notes from a full read of the tree at upstream `EA3CV/dxspider`
branch `mojo`. They describe what the code actually does, not what the old
manuals say. File references are to `perl/` unless stated otherwise.

Upstream:

- Canonical source: `git://scm.dxcluster.org/spider` (git protocol)
- HTTPS development mirror: `https://github.com/EA3CV/dxspider` (`mojo`)
- This fork: `https://github.com/9M2PJU/9M2PJU-dxspider` (`mojo`)

---

## 1. Process model

One Perl process. `cluster.pl` starts a Mojolicious `Mojo::IOLoop` and every
socket, timer and subprocess runs inside it.

There are no per-connection forks in the mojo branch. Long-running commands
are pushed into a `Mojo::IOLoop::Subprocess` (`DXSubprocess.pm`), which forks,
runs the command, serialises the result as JSON and returns it to the loop.
The only other child processes are created explicitly by `spawn()` in cron
entries and by `ExtMsg` connection scripts.

This matters for anything you add: a blocking call in a command handler or
in an `IOLoop` callback stalls every user and every peer link on the node.

### Boot sequence (`setup_start`)

1. Read `local/DXVars.pm` (node identity, paths, options) and `SysVar`.
2. Parse version info from `git describe` and `git branch`; fall back to
   `none`.
3. Build `/spider/local_data` etc., copy `initial_data/*` over `data/`
   with `cp -up`.
4. `DXPublicIP::init_startup` resolves the externally visible address
   (unless `$DXProt::disable_set_external_ip`).
5. Start listeners:
   - `IntMsg` on `$clusteraddr:$clusterport` (default `127.0.0.1:27754`)
     for `console.pl`, `dxweb`, `dxweb-admin` and other local tools.
   - Each entry in `@main::listen` (`local/Listeners.pm`), usually
     `ExtMsg` on port 7300, telnet for users and peers.
   - Optional `AGWMsg` (AGWPE), `BPQMsg` (BPQ32), `UDPMsg`.
6. `DXDupe::init`, `DXM->init` (system messages from `data/`), `CmdAlias`.
7. `DXProt->init` (bad lists, PC92 state, route engine).
8. `DXReg::init` (registration store).
9. Run `scripts/startup` as the node channel (`$main::me`).
10. `Geomag->init` (WWV), `WCY->init`, `AnnTalk::init`.
11. Create `$routeroot` (`Route::Node`) for the local node; this is the
    root of the routing tree and the parent of local users.
12. `Spot->init` (open sport logs and cache), optional `DXSql::init($dsn)`.
13. `DXMsg->init`, `DXCron->init`, `DXDb::load`, `RBN::init`, `QSL::init`,
    `BadWords::load`, `DXCIDR::init`.
14. `Local::init` if `local/Local.pm` defines it.
15. Register recurring timers and call `Mojo::IOLoop->start`.

Timers registered at the end of `cluster.pl`:

| Interval | Work |
|---|---|
| 0.5 s | `idle_loop` (BPQ input, `Local::process`) |
| 1 s | `per_sec`: reaping, `DXCommandmode::process`, `DXProt::process`, `DXMsg`, `DXDb`, `DXUser`, `AGWMsg`, `DXCron`, `RBN`, `DXTimer`, log flush, login throttle cleanup |
| 2 s | log flush |
| 5 s | `DXDupe::clean` |
| 60 s | `RBN::per_minute` |
| 600 s | `RBN::per_10_minute`, route cache write |
| 3600 s | `RBN::per_hour` |
| 86400 s | `per_day` (empty hook) |

`cease()` performs an ordered shutdown: disconnect users, disconnect nodes,
`Local::finish`, AGW/BPQ/UDP teardown, `QSL`, `RBN`, `DXDupe`, close `DXDb`,
write route cache, close listeners, stop the loop, flush logs, remove the
lock file. `shutdown` and signals funnel into it.

---

## 2. Transport layer and line framing

`Msg.pm` is the base connection class. It owns the socket, input and output
queues, line counters and the read callback. Subclasses:

| Class | Use |
|---|---|
| `ExtMsg` | Outbound TCP/telnet/AX.25/AGW connections; user logins; peer links; PROXY header handling |
| `IntMsg` | Local TCP connections from `console.pl`, DXWeb and DXWeb Admin. No telnet negotiation, trusted local peer |
| `AGWMsg` | AGWPE soundcard modem interface |
| `BPQMsg` | BPQ32 node interface |
| `UDPMsg` | UDP input |
| `AsyncMsg` | Generic async helper |
| `Internet` | HTTP client helper used by `download`, DXCC updates, etc. |

Every protocol message is a single line:

```
<Frame><channel-call>|<payload>
```

Frame letters seen in the code:

| Letter | Meaning |
|---|---|
| `A` | Initial login/connect frame from the client |
| `C` | Channel assignment (`C<call>`) |
| `I` | Input line into a channel |
| `D` | Normal data to the client |
| `B`, `E` | Line settings (binary, echo) |
| `L` | Log line |
| `X`, `R`, `N` | Web feed frames (human spots, RBN, announcements) |
| `Z` | Close/abort |

`ExtMsg` strips telnet IAC sequences and handles the login prompt state
machine. It also accepts a PROXY v1 line only from peers listed in
`@main::trusted_proxy_ips`; the real peer address is otherwise the TCP peer.
`IntMsg` is treated as local, but privilege is not granted just because the
address is 127.0.0.1: `DXCommandmode::start` drops `priv` to 0 unless
`ExtMsg::_direct_local` or a password was used (with the console path
exempted for the local console).

---

## 3. Channel model

`DXChannel` is the state vector for one connection. Instances are stored in
`%DXChannel::channels` keyed by callsign, and all channel behaviour lives in
the hash (an old, deliberate style).

Subclasses and their `sort` values:

| Class | sort | Notes |
|---|---|---|
| `DXProt` | `S` DXSpider node, `A` AK1A, `C` CLX, `X` DXNet, `R` AR-Cluster, `L` CC-Cluster | Inter-node PC protocol |
| `DXCommandmode` | `U` | Human user command interpreter |
| `RBN` | `N` | Reverse Beacon Network skimmer feed |
| `Web` / `Web::UserChannel` | `W` / logical | Web users multiplexed over `#WEB-n` |

`DXChannel::get`/`get_all`/`get_all_users`/`get_all_nodes` are the accessors.
`send`/`send_now`/`send_later` wrap the transport with the `D<call>|` frame
and health counters. `disconnect` tears down the channel, removes routing
entries, tells buddies, and notifies `DXHealth`.

### Login and admission (`main::new_channel`)

This is the single funnel for every connection:

1. Decode the first frame (`A`, `I`, `W`).
2. Reject bad IPs (`DXCIDR::find`) and VPN sources (`DXCIDR::find_vpn`).
3. Console duplicate handling: if a local console logs in as a call that is
   already connected, ask `Y/N` for takeover, with a 60 second timer. A
   confirmed takeover is pinned to the exact existing channel.
4. Web logins (`#WEB...`) are allocated the next free `#WEB-n` and become
   `Web` channels, not `DXCommandmode`.
5. Normalise calls (`G1TST-00` to `G1TST`, `-01` to `-1`), validate the
   callsign format, check lockout against the call and its base.
6. Check `badspotter` and `badnode` lists.
7. Apply the login throttle: `nextlogin` timestamps, `connlist` history,
   `$tmlinterval`, `$tmladd`, `$tmlmaxdelay`. Rapid reconnects are delayed or
   refused and logged.
8. Duplicate login policy: existing session is preserved unless a verified
   console takeover or an authenticated external login for the same call
   arrives; node duplicates are refused. `$allowmultiple` can hand out spare
   SSIDs for clients that connect several devices at once.
9. Enforce `$maxconnect_user` (default 12) and `$maxconnect_node` (0 =
   unlimited) using the routing table, ignoring SSIDs.
10. Create the `DXUser` if missing, pick the channel class by `sort`, wire
    callbacks and hand the first frame to `rec`.

Registration (`$reqreg`) and lockout are applied inside
`DXCommandmode::start`, not here.

---

## 4. Command layer

Commands are Perl fragments under `cmd/`, one file per command, optionally
in subdirectories (`cmd/show/dx.pl` means `show/dx`). `cmd/Aliases` maps
abbreviations and legacy names (`sh/u` to `show/user`, `sh/dxcc` to
`show/dx dxcc`, `s/p` to `send`, and so on).

`DXCommandmode::run_cmd`:

1. Splits command and argument text, normalises repeated slashes.
2. Rejects over-long or oddly shaped command names.
3. Expands `CmdAlias`.
4. Resolves exact names first, then prefixes, in `local_cmd/` before `cmd/`.
5. Loads the file as a package and calls `handle($self, $args)`.
6. Returns `(status, lines...)`. `status` false increments the error count;
   too many errors disconnect the user.

Handlers run with the channel as `$self`; they can call `run_cmd` again,
send directly, and read `$self->{user}`. `$self->inscript` is set while
running `scripts/startup`, `scripts/user_default` or peer scripts, which is
how handlers distinguish script context.

A `DXCluster::command` hook is called before the normal handler when that
package is loaded. It is used by the external DxCSS integration (see
`update_sysop.pl` for the other half of that seam). On a stock node the
package is absent and the hook is skipped.

Long commands: `DXCommandmode` can spawn the handler in `DXSubprocess` when
`$self->{nospawn}` is false. `Web::Actor` and `Web::UserChannel` implement
the same pattern with generation counters so a stale child cannot write into
a newer command's buffer.

---

## 5. PC protocol and routing

`DXProt` owns the peer connection, `DXProtHandle` decodes inbound frames,
`DXProtout` builds outbound ones, `DXProtVars` holds shared state.

Handled frames include:

| Frame | Purpose |
|---|---|
| PC10 / PC93 | Talk / chat, with origin and hop tracking (PC10 is converted to PC93 internally) |
| PC11 | DX spot (also PC61 variant with IP/quality) |
| PC12 / PC26 | Announcement / extended announcement |
| PC16 / PC17 | User records (add/delete) |
| PC18 / PC19 / PC20 / PC21 | Node identification, node/user sync, routing updates |
| PC22 / PC23 / PC24 / PC25 | WWV, WCY, other propagation data |
| PC28 to PC37 | Messages and bulletins |
| PC38 / PC39 / PC40 / PC41 | Node/route control |
| PC50 | Ping / link quality |
| PC51 | Node configuration |
| PC61 | RBN-style extended spot with IP and quality |
| PC73 | User data sync |
| PC84 / PC85 | Extended user records |
| PC92 A/C/D/K | Routing table convergence: add, config, delete, keepalive |

PC92 is the heart of the routing system. `Route::Node` and `Route::User`
hold the routing tree; `$main::routeroot` represents the local node. PC92
records are journalled (`$pc92_mutation_journal`) so a rejected packet can
be rolled back. `pc92_update_period` (4 h), short update after changes
(15 min), external node period (1 h) and keepalive (1 h) keep tables fresh.
PC93 replaces PC10 for chat and carries `to/from/via`, which is how
loop-safe delivery and duplicate suppression work.

Each link has input and output filters (`spots`, `wwv`, `wcy`, `ann`,
`route`, `pc92`), loaded by `Filter::load_dxchan`. `set/isolate` marks a
peer as passive so no traffic is forwarded to it; `set/hops` and hop tables
limit propagation depth.

Route filters (`accept/route`, `reject/route`, `accept/pc92`,
`reject/pc92`) are the main defence against a full feed flooding a slow or
distant link.

---

## 6. Spots, RBN and filters

`Spot.pm`:

- `prepare` normalises frequency, strips SSIDs from the spotter, adds DXCC,
  ITU, CQ zone and US state for both call and spotter, and carries IP,
  strength and quality.
- `add_local` writes a `^`-separated record to a per-day log (`spots/`),
  updates the in-memory cache (default 2 days), the total counters, and
  optionally inserts into SQL (`DXSql`).
- `dup_new`, `$dupecall`, `$calltick`, `$dupecallthreshold`,
  `$dupeqrgcall` implement per-call and per-frequency-rate dedupe. Skimmer
  floods are suppressed by raising the effective dupe interval for the call.
- `search` evaluates a filter expression over fields `f0` to `f16`
  (frequency, call, time, comment, spotter, DXCC, ITU, zone, state, IP,
  strength, quality).

`RBN.pm` is a full client for the RBN telnet feed. It maintains its own
connection and login, parses skimmer spots, maps modes (CW, RTTY, PSK,
FT8), applies `filterrbnspot`, recalculates DXCC and zone, then feeds spots
into the same pipeline. Rate limits and per-call heuristics live here.

`Filter.pm` compiles per-user or per-node filter files into anonymous subs.
Filters are ordered `reject` then `accept` entries keyed by name; the first
match wins. Storage is under `filter/<type>/<call>.pl` or
`filter/<type>/in_<call>.pl` for input filters. Newer files are JSON with a
compiled `asc` expression; legacy files are Perl. The filter DSL supports
`freq`, `on`, `call`, `info`, `spotter`, `dxcc`, `origin`, `itu`, `cq`,
`state`, `ip`, `db`, `q`, plus RBN-only fields.

`DXDupe.pm` is the generic, in-memory duplicate cache used by protocol
handlers; it intentionally holds nothing on disk.

---

## 7. User records

`DXUser.pm` maps callsign to a hash of fields declared in `%valid` and
exposed through `AUTOLOAD` accessors, plus `get`/`put`/`close`.
`$lru` (LRU cache) reduces database traffic.

Two storage backends:

- Legacy `DB_File` at `local_data/users.v3j`, B-tree keyed by callsign.
- SQLite (or MySQL) via `our $userdsn` in `DXVars.pm`. The shipped template
  sets `dbi:SQLite:dbname=$root/local_data/dxusers.db`, so a new install
  uses SQLite. The table is created and populated from `users.v3j` on first
  start.

`export_users` writes `local_data/user_json` (JSON), and startup restores a
missing SQLite database from that export if it exists, after integrity
checks. This is the migration and disaster-recovery path.

Privilege levels used in code and docs:

| Level | Meaning |
|---|---|
| 0 | Normal user |
| 1 | Remote node normal user RCMDs |
| 5 | Privileged commands (shutdown among them), normal remote node level |
| 8 | More privileged (disconnect) |
| 9 | Local sysop. Never assign to a remote user or node |

Fields cover identity (name, qth, qra, lat/long, email), preferences (page
length, prompt, language, want flags for spots/ann/RBN/WWV/WCY), routing
(homenode, here, buddies), security (passwd, passphrase, lockout,
registered, badip) and login bookkeeping (`connlist`, `lastin`, `lastseen`,
`nextlogin`).

`DXReg.pm` adds registration: requests are stored in
`local_data/registration.json`, templates in `local_data/reg_templates`.
Commands are `request/register`, `show/register`, `accept/register`,
`reject/register`, `remove/register`. Optional email (SMTP/SSL) and
Telegram notifications are configured in `DXVars.pm`. When enabled it forces
`$reqreg = 1` and `$passwdreq = 0`.

---

## 8. Messages, announcements, talk

`DXMsg.pm` implements the BBS. Message headers live in a queue structure,
bodies are streamed to files under `msg/`, and messages are forwarded peer
to peer with PC28/29/30/31/32/33/40/42/49 frames. `queue_msg` chunks large
messages (`$minchunk`/`$maxchunk`), `workclean` retries aborted transfers,
`clean_old` expires anything older than `$maxage` (30 days) unless kept.
`forward.pl`, `badmsg.pl` and `swop.pl` control distribution and swapping.
Local delivery is polled from the user prompt (`DXMsg::for_me`).

`AnnTalk.pm` caches announcements and talk for late joiners and handles
propagation to users and peers. `cmd/announce.pl` and `cmd/talk.pl` are the
user entry points.

---

## 9. Web stack (DXWeb and DXWeb Admin)

This is the largest recent addition and the part most likely to surprise.

`Web.pm` runs inside `cluster.pl`. A browser-facing application (`dxweb/`
or `dxweb-admin/`) opens one technical connection to the `IntMsg` listener
and logs in as `#WEB-n`. All browser users are multiplexed over that one
socket. Protocol layers:

- Transport: `A`, `C`, `I`, `D`, `X`, `R`, `N` frames (IntMsg line format).
- Content: JSON after the `|`, defined in `WebCluster_DXSpider_Protocol`.

Per-user state is a `Web::UserChannel` (inherits `DXCommandmode`) with a
`Web::ActorConn` placeholder connection. It never appears in
`%DXChannel::channels` as a socket owner, and its `disconnect` is a no-op so
that closing a browser user cannot tear down the shared transport.

Key mechanisms:

- `Web::Actor::spawn_cmd` runs commands in `DXSubprocess`, keyed by a
  generation counter; stale results are dropped.
- Feed frames (`X` human spots, `R` RBN, `N` announcements) are filtered per
  logical user via `Web::UserChannel` filters.
- Backpressure is explicit: `$web_hwm` (64 KiB) and `$web_hwm_resume`
  (32 KiB) bound the per-user feed backlog; a slow reader is paused instead
  of growing memory.
- Control responses are bounded by `$web_control_max` (512 KiB).
- `#WEB-n` channels are forced to effective privilege 0. A SYSOP callsign
  logging in through the web stays a normal user. Admin privileges exist
  only on the separate dxweb-admin path, which the server authorises
  itself.
- `DXSupervisor` is a read-only facade over `DXHealth` telemetry. It has no
  timers and no persistence; snapshots are generated on demand for
  `show/health` and the admin UI.
- `DXWeb::Admission` provides bounded per-IP connection and authentication
  rate limits in each web process.

Deployment (see `README_DXWeb`, `INSTALL_DXWEB.en`):

| Component | Direct port | Behind Nginx |
|---|---|---|
| DXWeb | 7380 | app on 7480 |
| DXWeb Admin | 7381 | app on 7481 |
| DXSpider IntMsg | 27754 | never exposed |
| DXSpider telnet | 7300 (example) | optional |

`dxweb/dxweb-manager.pl` is the transactional installer/manager;
`dxweb/dxweb-menu.pl` is the supported interactive entry point.
`dxweb/tools/` contains self-tests (`selftest.pl`, `menu-selftest.pl`,
`registration-web-selftest.pl`), backpressure checks and a slow-peer
simulator used to validate the bounded queues.

The browser app itself is a single-page vanilla JS application
(`dxweb/public/app.js`), plus `dxweb-admin/admin/admin.js`. There is no
build step and no framework dependency.

---

## 10. Monitoring, health and hardening

`DXHealth.pm` keeps bounded in-memory counters: connections by sort and
direction, protocol rejects (unknown/malformed), logical versus physical
message counts, PC92 mutations, operator events (bad list hits), duplicate
spots, and queue depths. All dimensions are capped so a hostile peer cannot
exhaust memory.

`DXSupervisor.pm` reads those counters and produces the snapshots used by
`show/health` (`status`, `connections`, `traffic`, `filtering`,
`diagnostics`, `origins`, `bursts`, `pc92`, `peers`, `queues`, `web`, `rbn`,
`topology`, `all`) and by the admin UI overview.

Hardening visible in the code:

- Bad IP and VPN lists (`local_data/badip.*`, `badip.vpn`) are CIDR-matched;
  `DXCIDR` falls back to a native matcher if `Net::CIDR::Lite` misbehaves on
  IPv6. Lists are validated and repaired at startup with backups in
  `local_data/badlist-backups`.
- Bad list parsing was moved off `eval` to a data parser, so a hostile list
  file cannot execute code.
- `badspotter`, `badnode`, `baddx`, `badword` lists are checked at login
  and during protocol handling.
- Bad list downloads reject HTML/XML bodies, so an error page cannot become
  a filter list.
- `DXPublicIP` normalises private, overlay and routed private addresses so
  PC92 announcements do not leak RFC1918 addresses.
- Duplicate session takeover is restricted to the local console and DXWeb
  Admin. Remote duplicates are rejected and the existing session is kept.
- PROXY headers are honoured only from configured trusted proxies.
- HTML/XML documents are rejected when loading hash-based bad lists.

---

## 11. Configuration and runtime layout

| Path | Contents |
|---|---|
| `local/DXVars.pm` | Node identity, options, user DB DSN, registration settings. Copy of `perl/DXVars.pm.issue` |
| `local/Listeners.pm` | `@listen` array of address/port/transport entries. Copy of `perl/Listeners.pm` |
| `local/Local.pm` | Optional hooks: `init`, `process`, `finish` |
| `local_cmd/` | Local commands, aliases (`Aliases`), `crontab`, startup scripts, overrides |
| `local_data/` | Persistent state: `dxusers.db`, `users.v3j`, `user_json`, `registration.json`, bad lists, route cache, debug logs, web session policy |
| `data/` | Prefix data, bands, bad lists, registration templates |
| `initial_data/` | Defaults copied into `data/` on start when newer |
| `initial_crontab` | Template jobs (downloads, prefix rebuilds, compression) |
| `msg/` | BBS spool, forwarding and swap tables, import directory |
| `filter/` | Filter trees by type (`spots`, `ann`, `route`, `wwv`, `wcy`, `pc92`) |
| `connect/` | Named connection scripts (`connect/`, `connect telnet host port`, expect/send pairs) |
| `scripts/` | `startup`, `user_default`, peer scripts |
| `spots/` | Daily spot logs (`*.dat`) and stats (`*.dys`) |
| `db/` | `DXDb` key-value databases |
| `sys/` | `$system` path, used by a few helpers |

`cmd/crontab` and `local_cmd/crontab` use a cluster-specific syntax:
`MM HH * * * run_cmd(...)` or `spawn(...)`, with `MM`/`HH` replaced at
install time by `initial_crontab`. Jobs run in the main process via
`run_cmd` or in a child via `spawn`.

---

## 12. Extension points

- New user command: add `cmd/<name>.pl` (or `cmd/<group>/<name>.pl`) with a
  `handle($self, $args)` returning `(ok, @lines)`. Use `$self->msg('e5')`
  for the standard privilege error, and check `$self->priv` explicitly.
- Local override: put the file in `local_cmd/` with the same relative name;
  it takes precedence over `cmd/`.
- New filter type: add a `$filterdef` (tag, sort, field index, parser) in
  the module that owns the data and a directory under `filter/`.
- New transport: subclass `Msg`, implement `new_server`, `login`,
  `enqueue`, `dequeue`, and add it to `cluster.pl`.
- Node behaviour: `Local::init/process/finish` in `local/Local.pm`.
- Startup actions: `scripts/startup` runs as `$main::me` (privilege 9).
- Per-user actions: `scripts/user_default` runs for every user login.
- Scheduled work: `local_cmd/crontab` with `run_cmd` or `spawn`.
- Web features: add routes in `dxweb/app.pl` or `dxweb-admin/admin.pl`;
  all cluster interaction must go through the `#WEB-n` JSON protocol, not
  direct database or channel access.

---

## 13. Testing and verification

There is no unit-test suite in the tree. What exists:

- `dxweb/tools/selftest.pl`, `menu-selftest.pl`,
  `registration-web-selftest.pl`: protocol and installer self-tests.
- `dxweb/tools/check_backpressure.sh`, `check_http_surface.sh`,
  `check_rx_only.sh`, `ws_check.pl`: live checks against a running app.
- `dxweb/tools/slow_dxs_peer.pl`, `slow_ws.pl`: simulators for slow peers
  and slow browsers.
- `perl/web-test.pl`: manual web protocol exerciser.
- `perl -c` on every module is the only static check.

Before deploying a change, at minimum: `perl -c` the touched modules, start
`cluster.pl` as sysop with a scratch `DXSPIDER_ROOT`, log in as sysop, run
`sh/version`, `sh/cluster`, `sh/health`, and check `local_data/debug` for
errors.

---

## 14. Known sharp edges

- Single process, single loop: any blocking operation (DNS, file copy,
  synchronous HTTP, large database scan in the main process) freezes all
  traffic. Use `DXSubprocess` or `Internet`.
- `DXUser` still supports three backends with different semantics; code
  that assumes SQL (transactions, `DBI`) breaks on `DB_File`.
- `DXDb` is a generic key-value store, not the DXCC database. DXCC and
  prefix lookups are `Prefix`/`USDB`.
- Spot storage is file-first, SQL-optional. `sh/dx` reads the in-memory
  cache and day files unless SQL is configured.
- `$main::routeroot->is_user` is used to detect logical web presence; a
  user without a `DXChannel` but in the route tree is still "connected".
  Anything that assumes channel presence must handle this case.
- The `DXCluster::command` hook and DxCSS handling in `update_sysop.pl` are
  dormant integration seams for an external product; they are not part of
  the documented stock behaviour.
- Some paths are hard-coded to `/spider` unless `DXSPIDER_ROOT` is set.
  Tests and tooling should set it.
- Documentation drift is real: `html/` manuals are older than the mojo
  branch, `Guide_DXS_EN` is current for installation, `README_DXWeb` and
  `README_DXReg.en` are current for the web and registration features.
