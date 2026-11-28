# DXSpider

<p align="center">
  <strong>A DX Cluster node software for Amateur Radio</strong><br>
  Written in Perl &middot; Originally authored by Dirk Koopman, G1TLH
</p>

<p align="center">
  <a href="https://www.dxcluster.org/">www.dxcluster.org</a> &middot;
  <a href="http://wiki.dxcluster.org">Wiki</a> &middot;
  <a href="https://github.com/9M2PJU/9M2PJU-dxspider">GitHub Mirror</a>
</p>

---

## What is DXSpider?

DXSpider is a **DX Cluster** node implementation for Amateur Radio. A DX
Cluster is a worldwide, real-time network of interconnected nodes that
distributes information of interest to radio amateurs, most notably:

- **DX spots** - reports of rare or interesting stations on the air
- **Announcements** (bulletins, DX-pedition news, contest info)
- **WWV / WCY propagation data** (solar flux, A/K indices, geomagnetic info)
- **Talk / messaging** between operators connected to the network
- **Personal and broadcast messages** (a small built-in BBS)
- **Routing and filtering** of all of the above between partner nodes

DXSpider is the most widely deployed open-source DX Cluster node on the
amateur radio hobby network. It interoperates with, and is the modern
successor to, the classic **AK1A** (Pavillion Software) packet cluster
software, as well as other implementations such as **CLX** and **AR-Cluster**.

The project was started in **1998** by **Dirk Koopman, G1TLH** (callsign of
node **GB7TLH**) and has been under continuous development ever since. It is
written entirely in **Perl 5** and runs on Linux, BSD and other Unix-like
systems.

## Original Author & Maintainership

| | |
|---|---|
| **Original author** | Dirk Koopman, **G1TLH** |
| **Started** | 1998 |
| **Reference node** | GB7TLH |
| **License** | Artistic License (see `COPYING`, `LICENSE`) |
| **Language** | Perl 5 (`>= 5.16.1`) |
| **Mailing list** | `dxspider-support@dxcluster.org` |
| **Website** | https://www.dxcluster.org/ |
| **Wiki** | http://wiki.dxcluster.org |

This repository is a fork of the `mojo` development branch, maintained by
**9M2PJU**. Development is led by **EA3CV**; the HTTPS mirror is
<https://github.com/EA3CV/dxspider>. The canonical upstream source is
`git://scm.dxcluster.org/spider` (git protocol) and downloads are at
<https://www.dxcluster.org/download/>.

---

## Features at a Glance

```mermaid
mindmap
  root((DXSpider))
    Networking
      AK1A PC protocol
      Loop-safe routing
      Per-interface route filters
      Isolation / passive mode
      IPv4 & AX.25 links
    Data Sources
      DX spots
      Announcements
      WWV / WCY
      RBN client
        CW / RTTY / PSK skimmers
        Rate-limited spot aggregation
    User Access
      Telnet
      AX.25 / AGW / BPQ
      Local console
      GTK console (gtkconsole)
      DXWeb browser client
      DXWeb Admin supervision UI
    Storage
      SQLite user database
      DB_File legacy user file
      JSON user export/import
      Daily spot logs plus optional SQL
    Operations
      Cron-style scheduling (DXCron)
      Filtering per user / per node / per link
      Message BBS
      Talk / conference
      Registration and password management (DXReg)
      Health and supervision (DXHealth / DXSupervisor)
      Bad IP and bad VPN lists
```

---

## Screenshots

DXWeb, the browser client. Spots, RBN, announcements, propagation data,
filters and a full command console.

![DXWeb spots](docs/images/dxweb-spots.png)

The visual filter builder, with a live preview of the native DXSpider
expression that will be saved.

![DXWeb filter builder](docs/images/dxweb-filters.png)

DXWeb Admin, the supervision interface. Node health, traffic, peers,
protocol counters, history, registration and maintenance in one place.

![DXWeb Admin overview](docs/images/dxweb-admin-overview.png)

These screenshots are generated from the real applications by
`node tests/web/screenshots.mjs`.

---

## Architecture

DXSpider is an event-driven daemon (`cluster.pl`) that listens for incoming
connections from users and other nodes, processes the **PC protocol** frames
that flow between cluster nodes, and dispatches commands to connected users.

```mermaid
flowchart LR
    subgraph Users
        TEL[Telnet client]
        AX[AX.25 / AGW / BPQ]
        GTK[GTK console]
        BROWSER[Browser]
        CON[console.pl]
    end

    APP[DXWeb / DXWeb Admin]

    subgraph Node["DXSpider node (cluster.pl)"]
        LIST[Listeners<br/>ExtMsg / IntMsg / AGW / BPQ]
        CMD[DXCommandmode<br/>user commands]
        PROT[DXProt<br/>PC protocol]
        ROUTE[Route / Route::Node<br/>routing & filters]
        CRON[DXCron<br/>scheduled jobs]
        RBN[RBN client<br/>skimmer feed]
        WEBH[Web.pm<br/>WEB-n multiplexing]
        REG[DXReg<br/>registration]
        SUP[DXSupervisor<br/>read-only telemetry]
        DB[(User DB<br/>SQLite / DB_File)]
        MSG[DXMsg<br/>BBS messages]
        ANN[AnnTalk<br/>announcements]
    end

    subgraph Peers["Partner nodes"]
        N1[Other DXSpider]
        N2[AK1A / CLX / AR-Cluster]
    end

    TEL --> LIST
    AX --> LIST
    GTK --> LIST
    CON --> LIST
    BROWSER --> APP
    APP --> WEBH
    WEBH --> LIST

    LIST --> CMD
    LIST --> PROT
    PROT --> ROUTE
    CMD --> DB
    CMD --> REG
    PROT --> DB
    CMD --> MSG
    CMD --> ANN
    PROT --> MSG
    PROT --> ANN
    ROUTE <--> N1
    ROUTE <--> N2
    RBN --> PROT
    CRON --> PROT
    SUP --> WEBH
```

### Core Perl modules

| Module | Responsibility |
|---|---|
| `cluster.pl` | The daemon; boot sequence and event loop |
| `DXChannel` | Base class for any connected channel (user, node, RBN, web) |
| `DXCommandmode` | User-facing command interpreter |
| `DXProt` / `DXProtHandle` / `DXProtout` | PC protocol handling and output |
| `Route` / `Route::Node` / `Route::User` | Loop-safe routing across the cluster network |
| `DXUser` | User records (SQLite, DB_File or MySQL backends) |
| `DXMsg` | Personal and broadcast message (BBS) handling |
| `AnnTalk` | Announcement and talk storage and propagation |
| `DXCron` | Cron-style scheduled tasks |
| `DXDb` | Generic key-value database engine used by `db*` commands |
| `DXSql` | Optional SQL spot store |
| `Prefix` / `USDB` | DXCC and prefix lookup, US state data |
| `Filter` | Per-user, per-node and per-link input and output filters |
| `Spot` | DX spot storage, dedupe and retrieval |
| `RBN` | Reverse Beacon Network client |
| `WCY` / `Geomag` | WWV and WCY propagation data handling |
| `Web` | WebCluster protocol, `#WEB-n` multiplexing, web actor model |
| `DXReg` | User registration, passwords and notification templates |
| `DXSupervisor` / `DXHealth` | Read-only telemetry and health snapshots |
| `DXCIDR` / `DXPublicIP` | Bad IP and VPN lists, public address normalisation |
| `DXSubprocess` | Forked execution for long-running commands |

The full set of modules lives in [`perl/`](perl/); user-facing commands live
in [`cmd/`](cmd/); connection definitions in [`connect/`](connect/).

---

## Repository Layout

```mermaid
flowchart TD
    ROOT[repo root]

    ROOT --> perl["perl/<br/>core modules & scripts"]
    ROOT --> cmd["cmd/<br/>user commands"]
    ROOT --> data["data/<br/>prefixes, bands, badwords, templates"]
    ROOT --> initial_data["initial_data/<br/>defaults copied to data/ at startup"]
    ROOT --> connect["connect/<br/>node connection scripts"]
    ROOT --> filter["filter/<br/>filter definitions"]
    ROOT --> msg["msg/<br/>BBS message spool"]
    ROOT --> scripts["scripts/<br/>startup & user defaults"]
    ROOT --> examples["examples/<br/>sample configs & hop tables"]
    ROOT --> src["src/<br/>optional C client"]
    ROOT --> gtkconsole["gtkconsole/<br/>GTK2 GUI client"]
    ROOT --> spider-web["spider-web/<br/>legacy Java web client"]
    ROOT --> dxweb["dxweb/<br/>DXWeb browser app & manager"]
    ROOT --> dxwebadmin["dxweb-admin/<br/>supervision and admin app"]
    ROOT --> docs["docs/<br/>internals notes"]
    ROOT --> html["html/<br/>admin/user/filter manuals"]
    ROOT --> sgml["sgml/<br/>SGML source of the manuals"]
    ROOT --> techdoc["techdoc/<br/>technical docs"]
    ROOT --> mrtg["mrtg/<br/>MRTG monitoring configs"]
    ROOT --> Geo["Geo/<br/>TAF weather decoding"]
    ROOT --> contrib["contrib/<br/>contributed bits"]
    ROOT --> SpiderConsole["SpiderConsole/<br/>console helper"]
    ROOT --> dxspider.service["systemd unit"]
    ROOT --> Changes["Changes<br/>detailed changelog"]
    ROOT --> UPGRADE.mojo["UPGRADE.mojo<br/>mojo branch upgrade notes"]
    ROOT --> RBN.mojo["RBN.mojo<br/>RBN client docs"]
```

---

## Protocol & Network Topology

DXSpider nodes form a **mesh** of peer-to-peer links. Each node maintains a
routing table of every other node and user it can hear, and forwards PC
protocol frames (spots, announces, WWV, node/user state) according to
per-interface **route filters**. Unlike AK1A, DXSpider is **loop-safe**:
redundant links are encouraged for resilience rather than forbidden.

```mermaid
flowchart LR
    A([Node A]) --- B([Node B])
    B --- C([Node C])
    C --- A
    A --- D([Node D])
    B --- D
    D --- E([Node E<br/>AK1A])
    C --- F([Node F<br/>CLX])

    U1((User 1)) -.telnet.-> A
    U2((User 2)) -.ax25.-> B
    U3((User 3)) -.telnet.-> D
    RBN[(Reverse Beacon<br/>Network)] ==> A
```

A spot entering at any node is fanned out to all reachable nodes, with each
link applying its own filters so that operators see only the traffic they
care about (by band, mode, DXCC, callsign pattern, etc.).

### The PC protocol

DXSpider speaks the **PC protocol** - the de-facto standard for inter-node
cluster communication, originally introduced by AK1A. Frames are short
text lines beginning with `PC` followed by a frame type number, e.g.:

```
PC11^<spotter>^<freq>^<spotted>^<hhmmss>^<comment>^<spotter's node>^~<hops>
PC12^<origin>^<text>^<node list>^~<hops>
PC16^<callsign>^<node>^<time>^<flags>
```

`DXProtHandle.pm` and `DXProtout.pm` implement the inbound and outbound
sides of this protocol. The mojo branch also relies heavily on newer frames:

- **PC92** (`A`, `C`, `D`, `K` records) keeps the routing tables converged.
  Every node advertises its users and neighbours, deletions are explicit,
  and keepalives refresh state. Records are journalled so a bad packet can
  be rolled back instead of corrupting the route tree.
- **PC93** carries talk and chat with an origin and hop count, which makes
  delivery loop-safe and lets duplicates be suppressed.
- **PC61** carries extended spots used by the RBN feed (IP, strength,
  quality).

Each link loads its own `spots`, `ann`, `wwv`, `wcy`, `route` and `pc92`
filters, so a node can forward a full national feed to one peer and a
restricted stream to another.

---

## Installation

> The current, authoritative procedure is [`Guide_DXS_EN`](Guide_DXS_EN)
> (Spanish: [`Guia_DXS_ES`](Guia_DXS_ES)). The installer below follows that
> guide and is the fastest path for a new node.

### One-line install (recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/9M2PJU/9M2PJU-dxspider/mojo/install.sh \
  -o /tmp/dxspider-install.sh
sudo bash /tmp/dxspider-install.sh
```

The script asks what to install (DXSpider only, with DXWeb, with DXWeb
Admin, or both), collects the callsign and station details, shows a plan and
then installs. It is interactive by default and safe to inspect first.

```bash
# DXSpider plus both web applications, no prompts
sudo bash /tmp/dxspider-install.sh --all \
  --call GB7ABC-2 --email sysop@example.org

# DXSpider only
sudo bash /tmp/dxspider-install.sh --dxspider-only --call GB7ABC-2

# Upgrade an existing node
sudo bash /tmp/dxspider-install.sh --upgrade

# Show what would happen, change nothing
bash /tmp/dxspider-install.sh --dry-run --call GB7ABC-2
```

Requirements: Debian, Ubuntu or Raspberry Pi OS, a sudo-capable account,
outbound HTTPS and about 1 GiB of RAM. The installer refuses to overwrite an
existing node. See [`docs/INSTALL.md`](docs/INSTALL.md) for every option,
what the script does and how to remove an installation.

### Manual install

#### Prerequisites

- Perl **5.16.1** or newer, plus **Mojolicious 7.26** or newer
- DBI and DBD::SQLite (default user backend), EV, JSON, JSON::XS,
  Data::Structure::Util, Math::Round, Net::CIDR::Lite
- Date::Parse, HTML::Parser, IO::Socket::INET6, Archive::Zip, Curses,
  Mail::Internet, Digest::SHA, LWP::UserAgent, DB_File
- Optional: IO::Pty and Turnstile modules for DXWeb Admin, Authen::SASL,
  Net::SMTP::SSL and Email::Sender for DXReg mail, libgtk2-perl for the GTK
  console, a JDK for the legacy Java client, an AX.25 stack for RF links

#### Manual quick start

```bash
# 1. As root: create the sysop account
sudo useradd -m -s /bin/sh sysop

# 2. As sysop: clone the mojo branch
sudo -iu sysop
git clone --branch mojo https://github.com/9M2PJU/9M2PJU-dxspider.git \
  /home/sysop/spider

# 3. As root: give the node its conventional /spider path
exit
sudo ln -s /home/sysop/spider /spider

# 4. As sysop: create runtime directories and local configuration
sudo -iu sysop
cd /spider
mkdir -p local local_cmd local_data
cp perl/DXVars.pm.issue local/DXVars.pm
cp perl/Listeners.pm local/Listeners.pm

# 5. Edit local/DXVars.pm ($mycall, $myalias, location, email) and enable
#    one listener in local/Listeners.pm (7300 is the conventional port)

# 6. Create the node and sysop user records (new installs only)
perl perl/create_sysop.pl

# 7. Start in the foreground and check the port
perl perl/cluster.pl
```

Do not run `create_sysop.pl` on an existing node. It initialises user
records and can destroy data. See the guide for upgrade rules.

### Connecting as a user

```bash
telnet <your-node-hostname> 7300
```

Use the port actually enabled in `local/Listeners.pm`. You will be prompted
for a callsign and can then issue cluster commands (`sh/dx`, `sh/wwv`,
`announce`, `talk`, `set/...`). See `html/usermanual_en.html` for the
classic command set and `help` or `apropos <keyword>` at the prompt for the
full list.

### Upgrading an existing node

```bash
curl -fsSL https://raw.githubusercontent.com/9M2PJU/9M2PJU-dxspider/mojo/upgrade.sh \
  -o /tmp/dxspider-upgrade.sh
sudo bash /tmp/dxspider-upgrade.sh
```

The upgrade helper checks the tree, refuses local changes, shows the target
versions, stops the services, takes a code and data snapshot, fast-forwards
the branch, checks syntax, restarts and verifies the node. Each run prints a
rollback command. See [`docs/UPGRADE.md`](docs/UPGRADE.md) for the options
and the recovery procedure.

---

## Running as a systemd service

The repository ships a legacy example unit ([`dxspider.service`](dxspider.service))
that runs `/spider/perl/cluster.pl` with `Group=sysop`. A typical modern
unit looks like this:

```ini
[Unit]
Description=DXSpider DX Cluster (mojo)
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=sysop
Group=spider
WorkingDirectory=/spider
ExecStart=/usr/bin/perl -w /spider/perl/cluster.pl
Restart=on-failure
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Adjust the Perl path, user and group to the installation. Do not run the
node as root. See section 9 of [`Guide_DXS_EN`](Guide_DXS_EN) for the full
checklist.

---

## Usage

### Operator commands (selected)

| Command | Description |
|---|---|
| `sh/dx [call] [n]` | Show recent DX spots, optionally filtered by callsign |
| `sh/wwv` | Show recent WWV propagation data |
| `sh/wcy` | Show WCY geomagnetic data |
| `sh/dxcc <prefix>` | Show the DXCC entity for a prefix (alias) |
| `sh/contest` | Show contest calendar |
| `announce <text>` | Send an announcement to the network |
| `talk <call> <text>` | Talk privately to another user |
| `accept/spots ...` / `reject/spots ...` | Build a spot filter |
| `set/here` / `unset/here` | Mark presence |
| `set/homebbs <node>` | Set your home BBS |
| `send <call> <subject>` (alias `sp`) | Send a personal message |
| `sh/u` (alias) / `sh/p` | Show users / messages |
| `bye` | Disconnect |

Run `help` or `apropos <keyword>` at the cluster prompt for the full list.
The command implementations live in [`cmd/`](cmd/), one file per command.

### Sysop commands (selected)

| Command | Description |
|---|---|
| `set/isolate <call>` | Isolate a partner node (passive mode) |
| `set/lockout <call>` / `unset/lockout <call>` | Block or unblock a callsign |
| `set/nextlogin <secs> <call>` | Delay the next permitted login |
| `set/privilege <n> <call>` | Change a user or node privilege level |
| `set/maxconnect <n>` | Limit concurrent user connections |
| `accept/route ...` / `reject/route ...` | Per-link route filters |
| `rcmd <node> <cmd>` | Run a command on a remote node |
| `load/badip` / `load/badnode` / `load/badspotter` | Reload filter lists |
| `testbadip [suffix] <ip>` | Test an address against the bad IP lists |
| `sh/health [topic]` | Health and protocol telemetry |
| `load/keps` | Load satellite keplerian elements |
| `export_users` | Export the user database to JSON |
| `sh/register` / `request/register` | Registration administration |
| `sh/seeme` | Show recent activity of a callsign |
| `sh/isolate` / `sh/node` | Show isolation / node routing state |

### Filters

DXSpider has a powerful per-user and per-node filtering system. Filters can
match on band, mode, DXCC country, callsign pattern, spotter, origin node,
and more. See [`html/filtering_en.html`](html/filtering_en.html) and the
[`filter/`](filter/) directory.

---

## The RBN client (mojo branch)

The mojo branch includes a built-in **Reverse Beacon Network** client that
ingests the high-volume skimmer spot stream from the RBN, deduplicates and
rate-limits it, and feeds curated spots into the cluster. Because the RBN
can emit tens of thousands of spots per hour, DXSpider applies heuristics
to make the flow manageable. See [`RBN.mojo`](RBN.mojo) for details.

```mermaid
sequenceDiagram
    participant RBN as Reverse Beacon Network
    participant C as DXSpider RBN client
    participant P as DXProt (PC protocol)
    participant N as Cluster network

    RBN->>C: raw skimmer spots (CW/RTTY/PSK)
    C->>C: dedupe + rate limit
    C->>C: validate callsigns
    C->>P: PC11 spot frames
    P->>N: fan-out to partner nodes
    P->>N: deliver to local users (per their filters)
```

---

## Web front-ends

Two modern web applications are part of the tree, and both talk to the node
through the native **WebCluster** protocol:

1. **`dxweb/`** (DXWeb) - the browser spot/command client. Users log in with
   a callsign and password, and the browser UI is served on port 7380
   (direct) or proxied through Nginx.
2. **`dxweb-admin/`** (DXWeb Admin) - supervision and administration:
   overview, peers, traffic, history, diagnostics and controlled maintenance
   on port 7381. It is a separate application with a separate service and a
   separate trust path.

Both open one technical `#WEB-n` connection to the local DXSpider `IntMsg`
listener (normally `127.0.0.1:27754`) and multiplex all browser users over
it as JSON requests and feeds. Web users are logical channels, not sockets.
The technical transport is never treated as a browser identity: a `#WEB-n`
channel has effective privilege 0 even when the callsign is a SYSOP. Admin
privileges exist only on the server-authorised admin path.

Installation and operation are covered by [`README_DXWeb`](README_DXWeb),
[`INSTALL_DXWEB.en`](INSTALL_DXWEB.en) and the interactive menu
`perl dxweb/dxweb-menu.pl`. The wire protocol is specified in
[`WebCluster_DXSpider_Protocol`](WebCluster_DXSpider_Protocol).

The older **`spider-web/`** Java applet and CGI client is still in the tree
for legacy use but is not the supported front-end.

DXWeb and DXWeb Admin are separate services: restart them after updating
their files, and restart DXSpider after updating Perl modules such as
`perl/Web.pm`.

---

## Monitoring and health

`sh/health` (SYSOP) exposes the in-memory telemetry collected by
`DXHealth` and `DXSupervisor`: connection counts, protocol rejects, queue
depths, PC92 state, peer topology, RBN and web activity, and filter
diagnostics. The same data drives the DXWeb Admin overview.

Sample MRTG configurations for graphing node activity (users, spots/min,
etc.) are provided in [`mrtg/`](mrtg).

---

## Documentation

| Document | Contents |
|---|---|
| [`Guide_DXS_EN`](Guide_DXS_EN) | Current unified install and upgrade guide (English) |
| [`Guia_DXS_ES`](Guia_DXS_ES) | Current unified install and upgrade guide (Spanish) |
| [`README_DXWeb`](README_DXWeb) | Web architecture, ports and service lifecycle |
| [`INSTALL_DXWEB.en`](INSTALL_DXWEB.en) | DXWeb and DXWeb Admin installation manual |
| [`README_DXReg.en`](README_DXReg.en) | Registration subsystem |
| [`WebCluster_DXSpider_Protocol`](WebCluster_DXSpider_Protocol) | `#WEB-n` JSON protocol |
| [`UPGRADE.mojo`](UPGRADE.mojo) | mojo branch upgrade notes |
| [`RBN.mojo`](RBN.mojo) | RBN client behaviour |
| [`docs/INSTALL.md`](docs/INSTALL.md) | Installer reference, options and removal |
| [`docs/UPGRADE.md`](docs/UPGRADE.md) | Guided upgrade, snapshots and rollback |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Internals: process model, protocols, data flow |
| [`docs/DXWEB-IMPROVEMENTS.md`](docs/DXWEB-IMPROVEMENTS.md) | Web modernisation plan and status |
| [`docs/dxweb/QUICKSTART.md`](docs/dxweb/QUICKSTART.md) | Ten-minute web installation and first login |
| [`docs/dxweb/CONFIGURATION.md`](docs/dxweb/CONFIGURATION.md) | Every web setting, default and scope |
| [`docs/dxweb/TROUBLESHOOTING.md`](docs/dxweb/TROUBLESHOOTING.md) | Symptom-based fixes for the web services |

Classic manuals live in [`html/`](html/) with SGML source in [`sgml/`](sgml/).
They predate the mojo branch in places:

| Manual | HTML |
|---|---|
| Installation | `html/installation_en.html` |
| Administration | `html/adminmanual_en.html` |
| User | `html/usermanual_en.html` |
| Filtering | `html/filtering_en.html` |
| FAQ | `html/spiderFAQ_en.html` |
| Cron | `html/cron.html` |
| Connect | `html/connect.html` |

There is also a community **Wiki** at <http://wiki.dxcluster.org>.

---

## Contributing & Support

- **Mailing list:** `dxspider-support@dxcluster.org` - the primary support
  channel. The `TODO` file is explicitly driven by requests made here.
- **Bugs & patches:** open an issue or pull request on this GitHub mirror,
  or post to the mailing list.
- **Upstream downloads:** <https://www.dxcluster.org/download/>

When reporting issues, please include your DXSpider build number (shown in
the startup banner and via `sh/version`), Perl version, OS, and the
relevant excerpt from the node log.

---

## License

DXSpider is distributed under the **Artistic License** (see
[`COPYING`](COPYING) and [`LICENSE`](LICENSE), Artistic License 2.0).

Copyright (c) 1998 Dirk Koopman, G1TLH, and contributors.

---

## Acknowledgements

DXSpider stands on the shoulders of the wider packet-cluster community:
the original **AK1A** software by Pavillion Software, **CLX** by DL6DBH and
others, and the many sysops who have run nodes, reported bugs, sent
patches, and kept the worldwide DX cluster network running for decades.

73 - de G1TLH and the DXSpider contributors
