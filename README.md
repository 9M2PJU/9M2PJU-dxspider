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

This repository is a fork/mirror maintained by **9M2PJU**. The upstream
project lives at <https://www.dxcluster.org/download/>.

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
      Java web client (spider-web)
    Storage
      DB_File (classic)
      SQLite (modern)
      MySQL (experimental)
      JSON user export/import
    Operations
      Cron-style scheduling (DXCron)
      Filtering per user / per node
      Message BBS
      Talk / conference
      Web front-end via Mojolicious
```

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
        WEB[Web / Java client]
    end

    subgraph Node["DXSpider node (cluster.pl)"]
        LIST[Listeners]
        CMD[DXCommandmode<br/>user commands]
        PROT[DXProt<br/>PC protocol]
        ROUTE[Route / Route::Node<br/>routing & filtering]
        CRON[DXCron<br/>scheduled jobs]
        RBN[RBN client<br/>skimmer feed]
        DB[(User DB<br/>DB_File / SQLite / MySQL)]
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
    WEB --> LIST

    LIST --> CMD
    LIST --> PROT
    PROT --> ROUTE
    CMD --> DB
    PROT --> DB
    CMD --> MSG
    CMD --> ANN
    PROT --> MSG
    PROT --> ANN
    ROUTE <--> N1
    ROUTE <--> N2
    RBN --> PROT
    CRON --> PROT
```

### Core Perl modules

| Module | Responsibility |
|---|---|
| `cluster.pl` | The daemon; main event loop |
| `DXChannel` | Base class for any connected channel (user or node) |
| `DXCommandmode` | User-facing command interpreter |
| `DXProt` / `DXProtHandle` / `DXProtout` | PC protocol handling and output |
| `Route` / `Route::Node` | Loop-safe routing across the cluster network |
| `DXUser` | User records (DB_File, SQLite or MySQL backends) |
| `DXMsg` | Personal & broadcast message (BBS) handling |
| `AnnTalk` | Announcement / talk storage and propagation |
| `DXCron` | Cron-style scheduled tasks |
| `DXDb` | Local DXCC / prefix database |
| `Filter` | Per-user / per-node input and output filters |
| `WCY` / `Geomag` | WWV / WCY propagation data handling |
| `DXSubprocess` | Long-running commands (e.g. `sh/dx`, web requests) |
| `Spot` | DX spot storage and retrieval |

The full set of modules lives in [`perl/`](perl/); user-facing commands live
in [`cmd/`](cmd/); connection definitions in [`connect/`](connect/).

---

## Repository Layout

```mermaid
flowchart TD
    ROOT[repo root]

    ROOT --> perl["perl/<br/>core modules & scripts"]
    ROOT --> cmd["cmd/<br/>user commands"]
    ROOT --> data["data/<br/>prefixes, bands, badwords, etc."]
    ROOT --> connect["connect/<br/>node connection scripts"]
    ROOT --> filter["filter/<br/>filter definitions"]
    ROOT --> msg["msg/<br/>BBS message spool"]
    ROOT --> scripts["scripts/<br/>startup & user defaults"]
    ROOT --> examples["examples/<br/>sample configs & hop tables"]
    ROOT --> src["src/<br/>optional C client"]
    ROOT --> gtkconsole["gtkconsole/<br/>GTK2 GUI client"]
    ROOT --> spider-web["spider-web/<br/>Java web client"]
    ROOT --> dxweb["dxweb/<br/>web assets"]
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
sides of this protocol.

---

## Installation

> Full instructions are in `INSTALL` and the `html/installation_en.html`
> manual. The summary below is for a typical Linux install.

### Prerequisites

- Perl **5.16.1** or newer (5.32+ recommended)
- A system user `sysop` with a home directory (conventionally `/spider`)
- The CPAN modules listed in `html/cpan.html` (notably `IO::Socket`,
  `Time::HiRes`, `DB_File`, and on the mojo branch `Mojolicious`,
  `DBI`/`DBD::SQLite` or `DBD::mysql`)
- Optional: `libgtk2-perl` for the GTK console, a JDK for the Java web
  client, an AX.25 stack (`ax25-tools`/`ax25-apps`) for RF links

### Quick start

```bash
# 1. Create the spider user and directory
sudo useradd -m -d /spider -s /bin/bash sysop
sudo chown sysop:sysop /spider

# 2. As sysop, clone the repo into /spider
sudo -u sysop git clone https://github.com/9M2PJU/9M2PJU-dxspider.git /spider

# 3. Create the sysop user record and local config
sudo -u sysop /spider/perl/create_sysop.pl
sudo -u sysop cp /spider/perl/DXVars.pm.issue /spider/local/DXVars.pm
#   edit /spider/local/DXVars.pm: set $mycall, $myalias, etc.

# 4. (Optional) enable SQLite user backend
#   add to /spider/local/DXVars.pm:
#   our $userdsn = "dbi:SQLite:dbname=\$root/local_data/dxusers.db";
sudo apt install libdbd-sqlite3-perl   # or your distro's equivalent

# 5. Start the node
sudo -u sysop /spider/perl/cluster.pl

# 6. Or, install the systemd unit
sudo cp /spider/dxspider.service /etc/systemd/system/
sudo systemctl enable --now dxspider
```

### Connecting as a user

```bash
telnet <your-node-hostname> 8000
```

You will be prompted for a callsign and can then issue cluster commands
(`sh/dx`, `sh/wwv`, `announce`, `talk`, `set/band`, etc.). See the
`html/usermanual_en.html` manual for the full command set.

---

## Running as a systemd service

The repository ships a systemd unit ([`dxspider.service`](dxspider.service)):

```ini
[Unit]
Description=DXSpider DX Cluster node
After=network.target

[Service]
EnvironmentFile=-/etc/default/dxspider
ExecStart=/spider/perl/cluster.pl > /dev/null
ExecReload=/bin/kill $MAINPID
KillMode=process
Restart=always
User=sysop
Group=sysop

[Install]
WantedBy=multi-user.target
Alias=dxspider.service
```

Optional environment overrides can be placed in `/etc/default/dxspider`.

---

## Usage

### Operator commands (selected)

| Command | Description |
|---|---|
| `sh/dx [call] [n]` | Show recent DX spots, optionally filtered by callsign |
| `sh/wwv` | Show recent WWV propagation data |
| `sh/wcy` | Show WCY geomagnetic data |
| `sh/dxcc <prefix>` | Show DXCC / prefix info |
| `sh/contest` | Show contest calendar |
| `announce <text>` | Send an announcement to the network |
| `talk <call> <text>` | Talk privately to another user |
| `set/band <band>` | Filter spots by band |
| `set/here` / `set/not_here` | Mark presence |
| `set/homenode <call>` | Set your home node |
| `sp <call> <subject>` | Send a personal message |
| `sh/u` / `sh/p` | Show users / spots |
| `bye` | Disconnect |

Run `help` or `apropos <keyword>` at the cluster prompt for the full list.
The command implementations live in [`cmd/`](cmd/), one file per command.

### Sysop commands (selected)

| Command | Description |
|---|---|
| `set/isolate <call>` | Isolate a partner node (passive mode) |
| `set/lookout <call>` | Mark a node as a lookout point |
| `set/register <call>` | Register a user |
| `rcmd <node> <cmd>` | Run a command on a remote node |
| `load/keps` | Load satellite keplerian elements |
| `export_users` | Export the user database |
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

DXSpider ships two optional web front-ends:

1. **`spider-web/`** - a Java applet + CGI client (`spider.cgi`) that runs
   alongside your web server and connects back to the cluster over TCP.
   Based on the CLX Java client by DL6DBH. Requires a JDK 1.3.1+ on the
   browser side.
2. **Mojolicious** (mojo branch) - a modern, event-driven web-socket
   manager that allows grafting a web UI onto the side of a running node.
   See [`UPGRADE.mojo`](UPGRADE.mojo).

---

## Monitoring with MRTG

Sample MRTG configurations for graphing node activity (users, spots/min,
etc.) are provided in [`mrtg/`](mrtg).

---

## Documentation

The authoritative manuals are in [`html/`](html/) and their SGML source in
[`sgml/`](sgml/):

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
