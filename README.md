# kb-agents downloads

Signed Linux releases of **Kobozo Agents** (kb-agents), the agent platform by
Kobozo. The source lives in a separate private repository; this repository is
the distribution channel. This README is written by the release workflow
(`installer/README.releases.md` in the source repository): edit it there, not
here.

## Quick start

On a fresh Debian or Ubuntu server, as a user with `sudo`:

```bash
curl -fsSL https://github.com/kobozo/kb-agents-releases/releases/latest/download/install.sh | sudo bash
```

The installer asks two things: the **public address** people will open (for
example `https://agents.example.com`) and the **e-mail address of the owner**.
It installs everything, starts kb-agents and ends with a one-time link: open it
to make the owner account. That's it.

Until the first stable release exists, use the edge channel:

```bash
curl -fsSL https://github.com/kobozo/kb-agents-releases/releases/download/edge/install.sh | sudo bash -s -- --channel edge
```

## What you need

- A Debian 12+ or Ubuntu 24.04+ machine, **amd64**, with systemd. A VM, a bare
  metal server or an unprivileged LXC container (Proxmox) all work.
- Root access (`sudo`, or a root shell).
- An **https address** for the app, pointed at this host by one of:
  - a **Cloudflare Tunnel** (no open ports, no certificates to manage; the
    installer can set it up, see below), or
  - a **reverse proxy** of your own (Caddy, nginx, Traefik, ...) that
    terminates TLS and forwards to the host's public port, **8792**.
- Room for the agents: every agent works in its own container, so plan CPU,
  memory and disk for the number of agents that run at the same time.

Everything else is installed by the installer: Node.js 24, PostgreSQL 18 with
pgvector, rootless Podman, a service account and the `kb-agents` CLI.

## Install

### Unattended (scripts, cloud-init)

Pass the answers as options after `bash -s --`:

```bash
curl -fsSL https://github.com/kobozo/kb-agents-releases/releases/latest/download/install.sh \
  | sudo bash -s -- --public-url https://agents.example.com --email you@example.com
```

### With a Cloudflare Tunnel

1. In the Cloudflare dashboard, Zero Trust, Networks, Tunnels: **Create a
   tunnel** (cloudflared) and copy its token.
2. Add a **public hostname** to the tunnel, for example `agents.example.com`,
   with service `http://127.0.0.1:8792`.
3. Install with the token; the installer runs the tunnel as a service:

```bash
read -rsp 'Tunnel token: ' CLOUDFLARED_TOKEN; echo; export CLOUDFLARED_TOKEN
curl -fsSL https://github.com/kobozo/kb-agents-releases/releases/latest/download/install.sh \
  | sudo --preserve-env=CLOUDFLARED_TOKEN bash -s -- --public-url https://agents.example.com --email you@example.com
```

`read -rs` keeps the token out of your shell history and out of `ps`.
`--cloudflared-token <token>` works as well, but then it is visible.

### With your own reverse proxy

The app listens for the proxy on `127.0.0.1:8792`. A proxy on the same host
needs nothing more. A proxy on another machine: let the app listen on the
host's network address and name the proxy, so its `X-Forwarded-For` is believed:

```bash
curl -fsSL https://github.com/kobozo/kb-agents-releases/releases/latest/download/install.sh | sudo bash -s -- --public-url https://agents.example.com --email you@example.com \
  --public-bind 192.168.1.20 --trusted-proxies 192.168.1.10
```

Point the proxy at `http://<host>:8792` (never at port 8790, that is the
internal port) and pass the `Host` header through. Caddy, for example:

```
agents.example.com {
  reverse_proxy 127.0.0.1:8792
}
```

### Open it and become the owner

At the end the installer prints a link like
`https://agents.example.com/uitnodiging/...`. Open it within 24 hours, fill in
your name, and you are the owner. Then add a **passkey** under *Mijn profiel*:
that is how you sign in from then on.

Lost the link, or it expired? `sudo kb-agents owner-link` makes a new one
(only as long as there is no owner yet). Invite everyone else from the app.

### Tailscale (optional)

kb-agents can also, or only, be reached inside a tailnet at
`https://<host>.<tailnet>.ts.net`, signed in through Tailscale: the tailnet
login of the host becomes the owner. Add `--tailscale`, and for an unattended
login an auth key (no tags, not ephemeral, pre-approved if device approval is
on; HTTPS certificates must be enabled in the tailnet):

```bash
read -rsp 'Tailscale auth key: ' TS_AUTHKEY; echo; export TS_AUTHKEY
curl -fsSL https://github.com/kobozo/kb-agents-releases/releases/latest/download/install.sh | sudo --preserve-env=TS_AUTHKEY bash -s -- --tailscale
```

With both `--public-url` and `--tailscale` the public address is the main one
and the tailnet address keeps working next to it. A host that is already in a
tailnet keeps its tailnet address.

### Installer options

| Option | Meaning |
|---|---|
| `--public-url <url>` | the https address people open (also `KB_PUBLIC_URL`) |
| `--email <address>` | the owner, who gets the one-time link (also `KB_OWNER_EMAIL`) |
| `--cloudflared-token <token>` | run a Cloudflare Tunnel on this host (prefer `CLOUDFLARED_TOKEN` in the environment) |
| `--public-port <n>` | the port the tunnel or proxy points at (default `8792`) |
| `--public-bind <ip>` | where that port listens (default `127.0.0.1`) |
| `--trusted-proxies <ips>` | addresses of a reverse proxy on another machine, comma separated |
| `--channel stable\|beta\|edge` | which releases this host follows (default `stable`) |
| `--auto-update on\|off` | install new releases of the channel by itself, at night (default `on`; a host installed before keeps its setting) |
| `--tailscale` | also (or only) the tailnet address |
| `--ts-authkey <key>` | join the tailnet unattended, implies `--tailscale` (prefer `TS_AUTHKEY`) |
| `--ts-hostname <name>` | the machine name in the tailnet (default: the hostname) |
| `--user <name>` | the service account the app runs as (default `kobozo`) |
| `--url <url>` | another releases repository, or a `file://` copy for an offline test |
| `--token <token>` | a GitHub token, only for a private releases repository |

Running the installer again on an installed host keeps its public address and
owner, so `curl ... | sudo bash` also repairs a host.

No curl on the machine (some minimal images)? Use `wget -qO- <url> | sudo bash`
with the same options.

### What the installer does

1. Installs the packages: Node.js 24 (NodeSource when the distribution has no
   24), PostgreSQL 18 with pgvector (PGDG), rootless Podman (uidmap,
   slirp4netns, passt, fuse-overlayfs), age, noVNC; cloudflared and Tailscale
   only when asked.
2. Creates the service account (`kobozo`) with lingering, a subuid/subgid range
   for rootless Podman and password-less sudo (the app installs desktop apps
   and tools for its agents itself).
3. Writes the public address to the account's `~/.config/kobozo/public.env`,
   `/etc/kb-agents` (channel, release URL, the release public key) and puts the
   `kb-agents` CLI in `/usr/local/bin`.
4. Runs the first `kb-agents update`: downloads the release, checks its
   signature, unpacks it under the service account and activates it: database
   and roles, the vault (OpenBao), backups, migrations, the app as a user
   service, a health check and the desktop service.
5. Prints the owner link.

In an unprivileged LXC container only 65536 ids exist, so the default
subuid range (100000 and up) does not. The installer then picks a range inside
the container, from 5000 up, of at least 60001 ids. Nothing to do yourself.

## Day to day

```bash
sudo kb-agents status            # version, channel, service and health
sudo kb-agents check             # what the channel offers now
sudo kb-agents update            # to the newest release of the channel
sudo kb-agents update --to 2026.12.10   # to one specific version, also back
sudo kb-agents rollback          # back to the previous release
sudo kb-agents logs -f           # the app's journal
sudo kb-agents configure --auto-update on    # or off
sudo kb-agents configure --channel beta      # follow another channel
sudo kb-agents owner-link        # a new owner link, while there is no owner yet
```

- **Automatic updates.** Between 03:30 and 05:00 (the host's clock) the host
  installs what its channel offers. New installs have this on; turn it off with
  `sudo kb-agents configure --auto-update off`. Hosts installed before
  automatic updates became the default stay as they were: `sudo kb-agents status`
  shows the setting, `sudo kb-agents configure --auto-update on` turns it on.
- After a `rollback`, or `update --to` an older version, automatic updates skip
  the release you left and go on with the next one. A release that fails to
  activate three nights in a row is skipped too; `sudo kb-agents update` still
  tries it.
- An update that is not healthy is rolled back by itself.
- `rollback` puts the previous release back; database migrations that the
  newer release ran stay in place.
- A host never steps back to an older release by itself: after switching from
  beta to stable it waits until stable passes the beta it runs.
- When an update stops with "its final checks failed", the new release does
  run, but a later check did not pass.
  Fix the cause, then `sudo kb-agents update --force`.

## Restore a backup on a new host

kb-agents makes encrypted backups (Platform, Back-ups in the app) of the vault,
the database with all chats and memory, work folders and files. To move to a
new machine or recover from a lost one:

1. Install kb-agents on the new host as above (same channel, or newer).
2. Look at the backups available at the source:

   ```bash
   sudo kb-agents backups sftp://kobozo@nas/backups/kobozo --ssh-key ~/kobozo-backup
   ```

3. Restore (the newest one, or one by name with `--run <kind/name>` as `backups` lists it):

   ```bash
   sudo kb-agents restore sftp://kobozo@nas/backups/kobozo --ssh-key ~/kobozo-backup
   ```

   The CLI asks for the **recovery key** (Platform, Back-ups, Herstelsleutel in
   the app; keep it outside kb-agents). It is never an argument, so it does
   not end up in your shell history.

Sources:

| Source | Example |
|---|---|
| a folder (a copy, a NAS mount) | `/mnt/nas/backups/kobozo` |
| SFTP | `sftp://user@host[:port]/path` with `--ssh-key <file>` |
| Google shared drive | `drive://<shared drive id>/<folder>` with `--sa-key <service account JSON>` |

After the restore the CLI activates the release again (migrations, vault
tokens, timers, the app). Sign in as before: the owner and the passkeys come
back with the database.

## Releases and channels

Versions are dates (UTC):

| Channel | Version | Where |
|---|---|---|
| stable | `2026.12.10`, a second that day `2026.12.10.2` | `releases/latest/download/` and tag `v2026.12.10` |
| beta | `2026.12.10-beta.1`, `-beta.2`, ... | the rolling `beta` pre-release and tag `v2026.12.10-beta.1` |
| edge | `2026.12.10-edge.N` | the rolling `edge` pre-release |

Within a day edge < beta < stable. The beta channel never falls behind stable.

Every release holds:

- `kb-agents-<version>-linux-amd64.tar.zst`: the app, its built web client and
  its dependencies;
- `kb-agents` (the CLI) with `kb-agents.sig`, and `install.sh`;
- `kb-agents-update.service` and `.timer` (automatic updates);
- `Kobozo-android.apk` (stable and beta, a few minutes after the release): the
  Android app;
- `manifest.json` with its Ed25519 signature, and `SHA256SUMS`.

The release public key is built into `install.sh` and `kb-agents`; a host
refuses anything the release key did not sign. To check a download by hand:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

## Android app

Open this on the phone to install the newest stable version (Android 9 or
newer; allow your browser to install apps when Android asks):

<https://github.com/kobozo/kb-agents-releases/releases/latest/download/Kobozo-android.apk>

Install a newer apk over the old one to update; the app shows a notice when there is
a newer stable version. The app from Google Play has
another signature: remove one before you install the other.

## Uninstall

```bash
sudo kb-agents uninstall
```

This stops the app and its timers and removes the CLI. The database, the vault,
the data of the service account and `/etc/kb-agents` stay; remove them by
hand once the data may go.

## Trouble

- **The installer stops right away with "give the address people open"**: it
  ran without a terminal and without options; pass `--public-url` and `--email`.
- **The public address gives an error, the host itself is fine**: the tunnel or
  proxy does not reach port 8792 yet. `curl -I http://127.0.0.1:8792/` on the
  host answers 200 when the app runs; check the tunnel's public hostname
  (`http://127.0.0.1:8792`) or the proxy target.
- **The owner link says it is expired or used**: `sudo kb-agents owner-link`.
- **Podman or the vault do not start in LXC**: check `/etc/subuid` for the
  service account; the installer sets a range inside the container.
- **Tailscale: "tagged devices" or no owner**: the auth key had tags. Make one
  without, `sudo tailscale logout`, run the installer again with the new key.
- **The sign-in screen does not sign in through Tailscale**: it says why. Either
  the phone uses the public address (open the `ts.net` address instead), or the
  Tailscale account on the phone has no user here: choose the account of the
  user in the Tailscale app, or let the owner invite that address.
- **Tailscale: `tailscale serve` fails**: HTTPS certificates are off in the tailnet.
- Logs: `sudo kb-agents logs -f`, and the CLI's own log in
  `/var/log/kb-agents-update.log`.
