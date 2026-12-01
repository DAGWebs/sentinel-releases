# Sentinel

**Sentinel** is a FiveM roleplay framework plus **Sentinel Host**, a server panel that replaces
txAdmin. Download one program, double-click it, and you have a web panel that installs FiveM, sets
up your server, and runs it.

This repository holds the **official releases** only. The source code is private.

> **License:** Sentinel is free to download and run for your own community. It's **not** open
> source: reselling, redistributing, or removing its security features is not allowed. See
> [LICENSE.md](LICENSE.md) and the [summary below](#license-summary).

---

## Contents

- [What's in a release](#whats-in-a-release)
- [Requirements](#requirements)
- [Install on Windows](#install-on-windows)
- [Install on Linux](#install-on-linux)
- [Create a Sentinel framework server](#create-a-sentinel-framework-server)
- [Your Sentinel license key](#your-sentinel-license-key)
- [Customizing the framework](#customizing-the-framework)
- [Reach the panel from anywhere (domain + HTTPS)](#reach-the-panel-from-anywhere-domain--https)
- [Run in the background (service)](#run-in-the-background-service)
- [Updating](#updating)
- [Checking a download is genuine](#checking-a-download-is-genuine)
- [Backups](#backups)
- [Troubleshooting](#troubleshooting)
- [License summary](#license-summary)

---

## What's in a release

Every release on the [Releases page](../../releases) has:

| File | What it is |
|---|---|
| `SentinelHost.exe` | Sentinel Host for **Windows** (10 or 11, 64-bit) |
| `SentinelHost-linux-x64` | Sentinel Host for **Linux** (64-bit, Ubuntu / Debian / Fedora and other glibc distributions) |
| `sentinel-framework-<version>.zip` | The Sentinel framework resources, signed. Sentinel Host downloads it for you; you rarely need it by hand. |
| `*.sha256` | A checksum for each file |

Sentinel Host has everything built in: Node.js, the panel, and its own database. Nothing else needs
to be installed.

## Requirements

- A 64-bit Windows 10/11 PC or Linux server. 4 GB RAM is the minimum; 8 GB or more is better with players online.
- A **FiveM server license key** (`cfxk_…`) from [portal.cfx.re](https://portal.cfx.re). It's free.
- A **Sentinel license key** (`SNTL-…`) to run the Sentinel framework. See [below](#your-sentinel-license-key).
  Other server types (default FiveM, recipes, imported servers) don't need one.
- **No database to install.** Sentinel Host has PostgreSQL built in and gives each framework server its
  own database automatically. (You can point a server at your own PostgreSQL, MySQL/MariaDB or
  MongoDB instead; see [Customizing](#customizing-the-framework).)
- Ports for players: **30120** TCP and UDP (and one more per extra server) forwarded to the computer.

## Install on Windows

1. Download **`SentinelHost.exe`** from the latest release.
2. Double-click it. If Windows SmartScreen warns you, choose **More info → Run anyway** (the exe isn't
   code-signed yet).
3. It installs itself to `%LOCALAPPDATA%\SentinelHost`, adds Desktop and Start menu shortcuts, starts
   its database and opens the panel in your browser.
4. Create your owner account. The browser that opens already has the setup code filled in.
5. The welcome page walks you through the optional extras: two-step sign-in, Discord/Google sign-in,
   email, your domain, and running in the background.

Keep the window open while you use it (or [install the service](#run-in-the-background-service)).
Closing it stops the panel and every game server it runs.

## Install on Linux

```bash
chmod +x SentinelHost-linux-x64
./SentinelHost-linux-x64
```

- You need `tar` and `xz` (`sudo apt install xz-utils` on Debian/Ubuntu) for FiveM's Linux build.
- Data lives in `~/.local/share/sentinel-host`, or `/var/lib/sentinel-host` when run as root.
- On a server without a desktop, the address and setup code are printed in the terminal. The panel
  only listens on this machine, so from your own computer run
  `ssh -L 40200:127.0.0.1:40200 you@your-server` and open `http://localhost:40200`.

## Create a Sentinel framework server

1. In the panel, open **Servers → New server** and pick **Sentinel framework**.
2. **Basics:** a name, your FiveM license key (`cfxk_…`), max players and port.
3. **Sentinel framework:** leave **Download the latest release** selected. Sentinel Host downloads
   the framework from this page, **checks its signature**, and installs it into the server. Tick
   *Include beta releases* to get betas.
4. **Review → Create.** Sentinel Host installs the recommended FiveM build, the framework and a
   `server.cfg`, creates the server's database in its built-in PostgreSQL, then starts the server.
   There's no database step: it's all automatic.
5. Enter your **Sentinel license key** under **License** in the panel (the server won't start the
   framework without a valid key).

Then connect in FiveM with `connect <your-ip>:30120` (or your domain).

## Your Sentinel license key

The framework checks its license with SentinelCAD when it starts and every few minutes after that.
Each key has a **production** and a **development** slot, and each slot locks to the first server
that uses it. Enter the key once in Sentinel Host (**License**). The panel passes it to the servers
it runs.

If the license check fails, the panel says why and won't start framework servers until it's fixed.
A short SentinelCAD outage doesn't stop a server that was already licensed.

## Customizing the framework

**Never edit the shipped `config/*.lua` files.** Updates replace them. Put your changes in
`sentinel_config` overrides instead, and they're applied on top of the shipped settings every time,
whatever version you run:

```
resources/[sentinel_framework]/[sentinel_core]/sentinel_config/overrides/shared/<resource>.lua   (sent to players)
resources/[sentinel_framework]/[sentinel_core]/sentinel_config/overrides/server/<resource>.lua   (server only)
```

```lua
-- overrides/server/sentinel_housing.lua
return {
    HousingConfig = {
        Buying = { MaxOwned = 5 },   -- only the settings you change; the rest stays as shipped
    },
}
```

- The release ships neutral defaults ("Sentinel Roleplay", example.com, a placeholder logo, no
  music or videos). Set your community's name, links, logo and loading-screen media with overrides
  and your own files.
- Keys, tokens and passwords go in `server.cfg` convars, never in config files.
- **Using your own database:** add `set sentinel_db_uri "postgres://user:pass@host:5432/db"` (or a
  `mysql://` / `mongodb://` address) to `server.cfg`. Sentinel Host then leaves the database to you.
- In Sentinel Host, **Configure** on a server edits common settings with forms, and **Files** edits
  anything else.

## Reach the panel from anywhere (domain + HTTPS)

**Panel settings → Domain & HTTPS** puts the panel (and optionally your server's web endpoint) on
your own domain with a real certificate, using Caddy and Cloudflare:

1. Click **Install Caddy**.
2. In Cloudflare, create an API token (**My Profile → API Tokens → Create Token → Edit zone DNS**)
   with **Zone → DNS → Edit** and **Zone → Zone → Read**, limited to your domain. Paste it and click
   **Check token**.
3. Add your addresses, e.g. `panel.yourdomain.com` for the panel. Choose **Proxied** (orange cloud)
   for web pages if you like.
4. **Save and apply.** DNS records are created for you, and HTTPS just works.

Notes:
- In Cloudflare, set **SSL/TLS → Full (strict)**. "Flexible" causes a redirect loop.
- Forward port **443** to the computer. Port 80 isn't needed.
- The **game itself can't go through Cloudflare's proxy**: keep the hostname players connect to
  (e.g. `play.yourdomain.com`) on **DNS only** (grey cloud).

## Run in the background (service)

**Panel settings → System → Install service** makes Sentinel Host start with the computer, keep
running without a window, and restart itself if it ever stops.

- **Windows:** approve the administrator prompt once. It runs as the `SentinelHost` service.
- **Linux:** the panel shows a one-line `sudo` command to run once (a systemd unit, `sentinel-host`).

The same page restarts the panel, Caddy, or everything. Game servers run inside the panel, so
restarting the panel restarts them (the panel tells you which are running first).

## Updating

**Sentinel Host:** download the new `SentinelHost.exe` and open it. It replaces the old version,
applies any database changes and keeps all your data. If it runs as a service, opening the new exe
updates the service (Windows asks for permission).

**The framework:** new servers always get the latest release. To update an existing server by hand:

1. Stop the server and back it up (**Backups → Back up now**) and back up its database.
2. Download `sentinel-framework-<version>.zip` and check it (see the next section).
3. Copy the zip's `files/resources/[sentinel_framework]` over the server's
   `resources/[sentinel_framework]`, and its `sentinel-release.json` next to `server.cfg`.
4. Start the server and check the console for override warnings (renamed settings).

Your `sentinel_config` overrides aren't in the zip, so they're never overwritten.

## Checking a download is genuine

Sentinel Host checks every framework download automatically: the file must match its published
SHA-256, and its contents must be signed by the official Sentinel release key. Anything changed,
added or unsigned is refused before it's installed.

To check a file by hand, compare its SHA-256 with the `.sha256` file and the release notes:

```powershell
# Windows (PowerShell)
Get-FileHash .\SentinelHost.exe -Algorithm SHA256
```
```bash
# Linux
sha256sum -c SentinelHost-linux-x64.sha256
```

The release key's id is printed in every release's notes. Only download from this page or through
Sentinel Host itself. Copies from anywhere else may be tampered with, and redistributing them
isn't allowed.

## Backups

Each server's **Backups** page makes ZIP backups now or on a schedule, checks them, and restores
them. Backups contain the server's **files only**. The framework's data (players, money, vehicles…)
lives in Sentinel Host's built-in PostgreSQL, in its data folder (`data/postgres`), so back that
folder up too, for example while Sentinel Host is stopped. If you use your own database, back it up
with its own tools (`pg_dump`, `mysqldump`).

## Troubleshooting

| Problem | Fix |
|---|---|
| SmartScreen blocks the exe | **More info → Run anyway**. The exe isn't code-signed yet. |
| "Port 40200 is already in use" | Something else uses the panel port. Close it, or change `panelPort` in `config.json` in the data folder. |
| New server can't find a framework release | Check the computer can reach github.com. Or choose **Use a folder on this computer** and point it at an unzipped `files/resources` folder from the release zip. |
| "failed its signature check" | The download was damaged or tampered with, so it wasn't installed. Try again; if it keeps failing, report it. |
| The framework won't start: license | Check **License** in the panel. Each key's production and development slots lock to the first server that uses them. |
| Players can't connect | Forward 30120 TCP **and** UDP. Keep the connect hostname **DNS only** in Cloudflare. |
| HTTPS redirect loop | Cloudflare **SSL/TLS** must be **Full (strict)**. |

Logs are in the data folder's `logs/` (`launcher.log`, `panel.log`, `postgres.log`, `caddy.log`) and
in each server's **Console**.

Found a bug? Open an issue in this repository with what happened, what you expected, and the
relevant log lines. Never post license keys, tokens or passwords.

## License summary

This is a summary; [LICENSE.md](LICENSE.md) is what counts.

**You may:**
- download Sentinel from the official channels and run it for **your own** servers;
- configure and customize it for your servers;
- write your own plugins for it, and share or sell **your own original** plugins, as long as they
  contain none of Sentinel's code and each user still needs their own copy and license key;
- run a server that earns money from your players (within Cfx.re's rules).

**You may not:**
- **sell, resell, rent, sublicense or bundle** Sentinel or any modified version of it (including in
  "server packs", on marketplaces, or as part of a paid setup service). Only the author may sell it;
- **redistribute** it: no re-uploads, mirrors or leaks;
- **remove, bypass or weaken its security**: the license key check, release signatures,
  plugin/extension validation, permission scopes, anti-cheat, audit logging or sign-in protections.
  This includes sharing tools or instructions that do so;
- remove copyright notices or pass Sentinel off as your own.

Breaking the license ends it, and license keys used in breach of it can be revoked. Sentinel comes
with no warranty. Third-party components (Node.js, PostgreSQL, Next.js, Caddy, WinSW and others) are
under their own licenses. FiveM is subject to Cfx.re's terms.

Copyright (c) 2026 DAGWebs. All rights reserved.
