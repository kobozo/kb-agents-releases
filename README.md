# kb-agents downloads

Signed Linux releases of **Kobozo Agents** (kb-agents), the agent platform by
Kobozo. The source lives in a separate private repository; this repository is
the distribution channel. This README is written by the release workflow
(`installer/README.releases.md` in the source repository): edit it there, not
here.

## What you need

- A Debian 12+ or Ubuntu 24.04+ machine, **amd64**, with systemd. A VM, a bare
  metal server or an unprivileged LXC container (Proxmox) all work.
- Root access (`sudo`, or a root shell).
- A **Tailscale** account. Sign-in to kb-agents goes through Tailscale Serve:
  the host joins your tailnet and the app is reachable only there, at
  `https://<host>.<tailnet>.ts.net`. In the Tailscale admin console,
  **HTTPS certificates must be enabled** (DNS, HTTPS Certificates).
- Room for the agents: every agent works in its own container, so plan CPU,
  memory and disk for the number of agents that run at the same time.

Everything else is installed by the installer: Node.js 24, PostgreSQL 18 with
pgvector, rootless Podman, Tailscale, a service account and the `kb-agents` CLI.

## Install

### 1. Make a Tailscale auth key (recommended)

With an auth key the host joins the tailnet without a browser step.
In the Tailscale admin console, Settings, Keys, **Generate auth key**:

- **No tags.** The tailnet login of the host becomes the owner of
  kb-agents; a tagged host has no login, and the installation refuses it.
- Not ephemeral (the host is a server and must stay in the tailnet).
- Pre-approved, if device approval is on in your tailnet.
- Reusable is not needed: one key per host.

Without a key, run `sudo tailscale up` yourself once the installer has put
Tailscale on the machine, and run the installer again.

### 2. Run the installer

Stable channel (the default):

```bash
read -rsp 'Tailscale auth key: ' TS_AUTHKEY; echo; export TS_AUTHKEY
wget -qO- https://github.com/kobozo/kb-agents-releases/releases/latest/download/install.sh \
  | sudo --preserve-env=TS_AUTHKEY bash
```

Edge channel (every merge to the development branch with green tests):

```bash
read -rsp 'Tailscale auth key: ' TS_AUTHKEY; echo; export TS_AUTHKEY
wget -qO- https://github.com/kobozo/kb-agents-releases/releases/download/edge/install.sh \
  | sudo --preserve-env=TS_AUTHKEY bash -s -- --channel edge
```

As long as there is no stable release yet, the stable command fails with a
404: use edge (or beta, `.../releases/download/beta/install.sh` with
`--channel beta`).

Already root? Use `bash` instead of `sudo --preserve-env=TS_AUTHKEY bash`.
`wget` is in every Debian and Ubuntu image;
`curl -fsSL <url> | sudo bash` works as well where curl is installed (without
curl that line ends silently, with exit code 0, and installs nothing).

`read -rs` asks for the key without showing it, so it stays out of your shell
history and out of `ps`. Without a key, leave out the `read` line and
`--preserve-env=TS_AUTHKEY`. `--ts-authkey <key>` also works, but then the key
is in your history and visible in `ps` while the installer runs.

### 3. Open it

When the installer is done it prints the address. Open
`https://<host>.<tailnet>.ts.net` from a device in the same tailnet, signed in
to Tailscale with the **same login as the host**: that person becomes the
owner.

### Installer options

Put them after `bash -s --`, for example `... | sudo bash -s -- --channel beta --auto-update on`.

| Option | Meaning |
|---|---|
| `--channel stable\|beta\|edge` | which releases this host follows (default `stable`) |
| `--auto-update on\|off` | install new releases of the channel by itself, within ten minutes (default `off`) |
| `--ts-authkey <key>` | join the tailnet unattended (prefer `TS_AUTHKEY` in the environment, see above) |
| `--ts-hostname <name>` | the machine name in the tailnet (default: the hostname) |
| `--user <name>` | the service account the app runs as (default `kobozo`) |
| `--url <url>` | another releases repository, or a `file://` copy for an offline test |
| `--token <token>` | a GitHub token, only for a private releases repository |

### What the installer does

1. Installs the packages: Node.js 24 (NodeSource when the distribution has no
   24), PostgreSQL 18 with pgvector (PGDG), rootless Podman (uidmap,
   slirp4netns, passt, fuse-overlayfs), age, noVNC, Tailscale.
2. Joins the tailnet (with the auth key) and checks that Tailscale runs.
3. Creates the service account (`kobozo`) with lingering, a subuid/subgid range
   for rootless Podman and password-less sudo (the app installs desktop apps
   and tools for its agents itself).
4. Writes `/etc/kb-agents` (channel, release URL, the release public key) and
   puts the `kb-agents` CLI in `/usr/local/bin`.
5. Runs the first `kb-agents update`: downloads the release, checks its
   signature, unpacks it under the service account and activates it: database
   and roles, the vault (OpenBao), backups, migrations, the app as a user
   service, a health check, the desktop service, and `tailscale serve` on 443.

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
sudo kb-agents configure --channel beta --auto-update on
```

- An update that is not healthy is rolled back by itself.
- `rollback` puts the previous release back; database migrations that the
  newer release ran stay in place.
- A host never steps back to an older release by itself: after switching from
  beta to stable it waits until stable passes the beta it runs.
- When an update stops with "its final checks failed", the new release does
  run, but a later check (for example the address via Tailscale) did not pass.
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
tokens, timers, the app). Sign in as before; the owner is the same tailnet login.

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
- `manifest.json` with its Ed25519 signature, and `SHA256SUMS`.

The release public key is built into `install.sh` and `kb-agents`; a host
refuses anything the release key did not sign. To check a download by hand:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

## Uninstall

```bash
sudo kb-agents uninstall
```

This stops the app and its timers and removes the CLI. The database, the vault,
the data of the service account and `/etc/kb-agents` stay; remove them by
hand once the data may go.

## Trouble

- **Nothing happens after `curl ... | sudo bash`**: curl is missing; use the
  `wget` line.
- **"tagged devices" or no owner**: the auth key had tags. Make one without,
  `sudo tailscale logout`, run the installer again with the new key.
- **`tailscale serve` fails**: HTTPS certificates are off in the tailnet.
- **Podman or the vault do not start in LXC**: check `/etc/subuid` for the
  service account; the installer sets a range inside the container.
- Logs: `sudo kb-agents logs -f`, and the CLI's own log in
  `/var/log/kb-agents-update.log`.
