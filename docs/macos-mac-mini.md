# Mac mini media server

Option A in this repository: an Apple Silicon **Mac mini (M4)** running a current macOS release (verified on macOS 26). **Plex** is the native macOS app. **Radarr**, **Sonarr**, **SABnzbd**, and **Bazarr** run in Docker Compose under **OrbStack** (verified with OrbStack 2.2.5).

Option B runs Plex, Radarr, Sonarr, and SABnzbd in Docker Compose on Ubuntu. Bazarr is in the Mac Compose file only. See the [Ubuntu guide](ubuntu.md).

This is a documented working layout. Adapt paths, IDs, and application settings to your machine. The example Compose file is [`macos/compose.yaml`](../macos/compose.yaml). Copy it to `~/media-server/compose.yaml`.

Addresses in this guide are placeholders. Use your own LAN address anywhere you see `<mac-mini-ip>`. A typical home LAN uses addresses shaped like `192.168.1.x`. Volume names are placeholders such as `/Volumes/<Drive>`.

## Hardware and networking

| Piece | How this machine is set up |
| --- | --- |
| Computer | Apple Silicon Mac mini (M4) |
| OS | macOS, with the native Plex Media Server app |
| Network | Wired only. Wi-Fi is off. |
| Ethernet | Built-in Ethernet (`en0`) failed. Traffic uses a USB 5GbE adapter. |
| Address | DHCP reservation on the gateway, so the adapter keeps `<mac-mini-ip>` |
| Switch | Small switch between the Mac and the gateway (a UniFi Flex Mini on this machine) |
| Disks | External enclosure with two drive bays and one NVMe slot. Volumes appear under `/Volumes/<Drive>` |

Keep the Mac on the USB adapter. A DHCP reservation matters because remote access and the Radarr/Sonarr download client both use that address. Wake-on-LAN only works if the USB adapter itself supports magic packets.

## Power

The Mac stays awake, comes back after a power loss, and may wake from the network:

```bash
sudo pmset -a sleep 0 disksleep 0 autorestart 1 womp 1
pmset -g
```

| Setting | Value | Effect |
| --- | --- | --- |
| `sleep` | `0` | The system does not idle-sleep |
| `disksleep` | `0` | pmset does not spin disks down on its own timer |
| `autorestart` | `1` | The Mac turns itself on after power returns |
| `womp` | `1` | Wake on LAN (magic packet) is enabled |

`-a` applies the settings to every power source. A Mac mini runs from the wall adapter. Some USB enclosures still spin down on their own; if a volume disappears, check the enclosure as well as `pmset`.

Turn Spotlight off on each media volume so large libraries are left alone:

```bash
sudo mdutil -i off "/Volumes/<Drive>"
mdutil -s "/Volumes/<Drive>"
```

Repeat for every media volume.

## Login Items

Startup is Login Items only. This setup does not add LaunchAgents, LaunchDaemons, or a login script.

In **System Settings → General → Login Items**, allow these apps to open at login:

| App | Why it starts |
| --- | --- |
| **Plex Media Server** | Native server on port 32400 |
| **OrbStack** | Docker engine for Radarr, Sonarr, SABnzbd, and Bazarr |
| **Tailscale** | Remote administration on this machine |

Tailscale is listed because this Mac opens it at login for remote administration. Skip it if you do not use it. This page does not set up a tailnet. OrbStack and Plex Media Server are the two Login Items the media stack needs.

Open each app once before relying on Login Items, and accept the macOS permission prompts (see [Gotchas](#gotchas)).

## Disks

macOS mounts these drives under `/Volumes`. Plex, running as a Mac app, reads those paths directly. Radarr and Sonarr see the same folders through Compose bind mounts.

### Layout

| Volume | Format on this server | Host path | Who writes |
| --- | --- | --- | --- |
| `/Volumes/<Movies>` | exFAT | `/Volumes/<Movies>/Media/Movies` | Radarr, via `/movies`. Bazarr writes subtitle files beside the movies. |
| `/Volumes/<TV>` | exFAT | `/Volumes/<TV>/Media/TV Shows` | Sonarr, via `/tv`. Bazarr writes subtitle files beside the episodes. |
| `/Volumes/<NTFS-Drive>` | NTFS | `/Volumes/<NTFS-Drive>/Media/TV Shows` | Nobody. Sonarr and Bazarr see it read-only at `/tv2`. |

Project directory, separate from the media disks:

```text
~/media-server/
  compose.yaml    # copy of macos/compose.yaml
  downloads/      # shared by Radarr, Sonarr, and SABnzbd
  radarr/         # app data; contains secrets
  sonarr/         # app data; contains secrets
  sabnzbd/        # app data; contains secrets
  bazarr/         # app data; contains secrets
```

Plex data does **not** live in that folder. The native app uses `~/Library/Application Support/Plex Media Server`.

Replace `<Movies>`, `<TV>`, and `<NTFS-Drive>` with the names macOS shows in Finder. Confirm the disks are mounted before starting Compose:

```bash
ls -ld "/Volumes/<Movies>/Media/Movies" \
       "/Volumes/<TV>/Media/TV Shows" \
       "/Volumes/<NTFS-Drive>/Media/TV Shows"
```

### Read-only NTFS

macOS mounts NTFS read-only with the built-in driver. This server does not add a third-party NTFS driver. Sonarr can read the shows already stored on `/Volumes/<NTFS-Drive>`, and Plex can play them. New episodes cannot be imported onto that disk until it is reformatted or the files move to the writable TV volume. That move is not planned. Bazarr can see those shows at `/tv2` and cannot write `.srt` files beside them.

`/tv2` is the read-only mount in [`macos/compose.yaml`](../macos/compose.yaml). Keep new Sonarr imports on `/tv`.

## Install Plex

For a new library, follow the steps below. To bring an existing Ubuntu Compose library across, install the app, quit it, and follow [Move a library onto the Mac](#move-a-library-onto-the-mac) before you add libraries. Copying the data directory is what keeps watch history.

1. Download **Plex Media Server** for Mac (Apple Silicon) from [Plex's media server downloads](https://www.plex.tv/media-server-downloads/). The app on this machine was 1.43.6 at move time; newer builds are fine.
2. Put **Plex Media Server** in `/Applications` (`/Applications/Plex Media Server.app`).
3. Open it and sign in with your Plex account. Finish the claim step in the browser. A claim code is a secret; leave it out of git, notes, and screenshots.
4. Allow incoming connections if macOS asks. The server listens on port **32400**.
5. Add each library folder as a `/Volumes/<Drive>/...` path. Plex on the Mac does not see the container paths `/movies` and `/tv`.

| Plex library folder | Points at |
| --- | --- |
| Movies | `/Volumes/<Movies>/Media/Movies` |
| TV | `/Volumes/<TV>/Media/TV Shows` and `/Volumes/<NTFS-Drive>/Media/TV Shows` |

Any extra library you already had (a holiday collection, for example) gets the same treatment: a real folder on a mounted volume.

Plex stores its database and metadata in:

```text
~/Library/Application Support/Plex Media Server
```

The account token lives in the defaults domain `com.plexapp.plexmediaserver`. Reading that domain with `defaults` prints the token. Leave that output out of the repo, a gist, or a pull request. The same value is inside `Preferences.xml` in the data directory.

## OrbStack and Compose

### Install OrbStack

Install [OrbStack](https://orbstack.dev/), then confirm the Docker CLI it provides:

```bash
docker version
docker compose version
```

OrbStack is the Docker runtime and the place you look at containers. Portainer is not part of this setup.

The first time a container bind-mounts a folder in your home directory, macOS asks for access (Desktop, Documents, and similar protected locations). Accept the prompt. Dismissing it can leave container creation hanging. See [Gotchas](#gotchas).

### Project directory

```bash
mkdir -p "$HOME/media-server/downloads"
cp /path/to/this/repo/macos/compose.yaml "$HOME/media-server/compose.yaml"
```

Edit `~/media-server/compose.yaml`:

- Set `PUID` and `PGID` from `id -u` and `id -g`. On this Mac those are `501` and `20` (`staff`).
- Set `TZ` to your time zone. The sample uses `America/Chicago`.
- Replace `/Volumes/<Movies>`, `/Volumes/<TV>`, and `/Volumes/<NTFS-Drive>` with your volume names.

`~/media-server` should stay outside the git clone. The directories `radarr/`, `sonarr/`, `sabnzbd/`, and `bazarr/` hold API keys and databases.

### What the Compose file runs

| Service | Image | Host port | Container paths |
| --- | --- | --- | --- |
| Radarr | `lscr.io/linuxserver/radarr:latest` | `7878` | `/config`, `/downloads`, `/movies` |
| Sonarr | `lscr.io/linuxserver/sonarr:latest` | `8989` | `/config`, `/downloads`, `/tv`, `/tv2` (read-only) |
| SABnzbd | `lscr.io/linuxserver/sabnzbd:latest` | `8080` | `/config`, `/downloads` |
| Bazarr | `lscr.io/linuxserver/bazarr:latest` | `6767` | `/config`, `/movies`, `/tv`, `/tv2` (read-only) |

Every service uses `PUID=501`, `PGID=20`, `TZ=America/Chicago`, and `restart: unless-stopped`. The project name is `media-server`.

Media mounts use the long bind form with `create_host_path: false`. If a disk is unplugged, Compose fails that mount instead of creating an empty directory and letting Radarr or Sonarr import into it. Config and download folders live under `~/media-server` and are safe to create locally.

LinuxServer images publish Apple Silicon builds, so this file runs on arm64 under OrbStack.

### Start

Mount the disks first, then:

```bash
cd "$HOME/media-server"
docker compose config
docker compose pull
docker compose up -d
docker compose ps
```

`docker compose config` should print resolved services and no interpolation errors. `up` should fail while a `/Volumes/<Drive>` path is missing. That is the `create_host_path: false` behavior. Plug the disk in and run `up` again.

From another computer on the same LAN:

| App | URL |
| --- | --- |
| Radarr | `http://<mac-mini-ip>:7878` |
| Sonarr | `http://<mac-mini-ip>:8989` |
| SABnzbd | `http://<mac-mini-ip>:8080` |
| Bazarr | `http://<mac-mini-ip>:6767` |
| Plex | `http://<mac-mini-ip>:32400/web` |

## Wire the apps together

1. Finish SABnzbd's setup wizard with your Usenet provider. Completed downloads belong under `/downloads`.
2. Add the Mac to SABnzbd's host whitelist, or the web UI rejects requests whose `Host` header it does not expect. In SABnzbd, open **Settings → Special → host_whitelist** (the same key is in `sabnzbd.ini`) and include `localhost`, `127.0.0.1`, `<mac-mini-ip>`, and the Mac's local hostname. `sabnzbd.ini` also holds the API key. Keep the file out of git.
3. In Radarr, set the root folder to `/movies`. Add SABnzbd as the download client at `http://<mac-mini-ip>:8080` with the API key from the SABnzbd UI. Containers on this Compose network can also reach the hostname `sabnzbd` on port `8080`. This server uses the LAN address.
4. In Sonarr, set the writable root folder to `/tv` and point SABnzbd at the same place. Series that already live on the NTFS disk use paths under `/tv2`. New imports stay on `/tv`.
5. In Plex, point libraries at the `/Volumes/<Drive>` folders in [Install Plex](#install-plex).
6. Connect Radarr and Sonarr to Plex, turn on Plex's hourly library scan, and finish Bazarr in the app. Those steps are in [Plex scans after imports, and Bazarr](#plex-scans-after-imports-and-bazarr). On this Mac, Bazarr reaches Radarr at `radarr:7878` and Sonarr at `sonarr:8989`.

An optional SABnzbd notification webhook can tell an automation tool that a download finished. A webhook URL is a secret. Leave it out of git.

Indexer and import-list credentials stay inside Radarr and Sonarr. Refresh any credential that expired after a move, and keep the new value in the app.

## Plex scans after imports, and Bazarr

On December 22, 2026 this Mac gained three related changes. macOS FSEvents does not reliably notice file writes that Radarr and Sonarr make from inside Docker onto the external drives. Plex was missing newly imported media until someone started a scan by hand. Radarr and Sonarr now notify Plex directly, Plex also scans the libraries every hour as a backup, and Bazarr is in the Compose stack for subtitles.

Plex on the Mac reads `/Volumes/<Drive>` paths. Radarr and Sonarr see the same folders as `/movies` and `/tv`. The Connect notifications below map those container paths to the host paths Plex already uses.

The Plex account token is `PlexOnlineToken`. On this Mac it can be read from the defaults domain `com.plexapp.plexmediaserver`. That command prints the token. Use `<PLEX_TOKEN>` in notes, and leave the real value out of git, a gist, a pull request, and shell history you plan to share.

```bash
defaults read com.plexapp.plexmediaserver PlexOnlineToken
```

### 1. Add a Plex Media Server connection in Radarr

Confirm Radarr can reach Plex on the Mac from inside Docker. HTTP 200 is the expected result:

```bash
docker exec radarr curl -sS -o /dev/null -w "%{http_code}\n" \
  http://host.docker.internal:32400/identity
```

In Radarr, open **Settings → Connect → + → Plex Media Server**. The same connection can be created through `/api/v3/notification`. Name it something you will recognize, such as `PlexMini`.

| Setting | Value |
| --- | --- |
| Host | `host.docker.internal` |
| Port | `32400` |
| Use SSL | Off |
| Auth Token | `<PLEX_TOKEN>` |
| Update Library | Enabled |
| Map Paths From | `/movies` |
| Map Paths To | `/Volumes/<Movies>/Media/Movies` |
| Triggers | On Import/Download, On Upgrade, On Rename, On Movie Delete, On Movie File Delete, On Movie File Delete For Upgrade |

Test the connection, then save. A successful API test returns HTTP 204. The UI shows a green check.

### 2. Add a Plex Media Server connection in Sonarr

In Sonarr, open **Settings → Connect → + → Plex Media Server**. The same connection can be created through `/api/v3/notification`. Name it the same way, such as `PlexMini`.

| Setting | Value |
| --- | --- |
| Host | `host.docker.internal` |
| Port | `32400` |
| Use SSL | Off |
| Auth Token | `<PLEX_TOKEN>` |
| Update Library | Enabled |
| Map Paths From | `/tv` |
| Map Paths To | `/Volumes/<TV>/Media/TV Shows` |
| Triggers | On Import/Download, On Upgrade, On Rename, On Series Add, On Series Delete, On Episode File Delete, On Episode File Delete For Upgrade |

Test the connection, then save. A successful API test returns HTTP 200.

The Connect form has one path map. New Sonarr imports land on `/tv`, which is the writable TV volume. Shows that already live on the NTFS disk stay under `/tv2` and `/Volumes/<NTFS-Drive>/Media/TV Shows`. The hourly scan in the next step still covers that second library folder.

### 3. Enable Plex's hourly library scan

The Connect notifications are the primary path. The periodic scan is the backup when a notification is missed.

In Plex, open **Settings → Library**. Enable **Scan my library periodically** (`ScheduledLibraryUpdatesEnabled=1`) and keep **Library scan interval** (`ScheduledLibraryUpdateInterval`) at `3600` seconds, which is every hour.

The same preference can be set on the Mac:

```bash
curl -sS -X PUT -H "X-Plex-Token: <PLEX_TOKEN>" \
  "http://localhost:32400/:/prefs?ScheduledLibraryUpdatesEnabled=1"
```

Confirm both values:

```bash
curl -sS -H "X-Plex-Token: <PLEX_TOKEN>" \
  "http://localhost:32400/:/prefs"
```

Look for `ScheduledLibraryUpdatesEnabled` set to `1` and `ScheduledLibraryUpdateInterval` set to `3600`. The response includes other preferences. Do not paste it into git.

### 4. Add Bazarr to the Compose stack

Back up the project Compose file before you edit it:

```bash
cd "$HOME/media-server"
cp compose.yaml compose.yaml.bak-bazarr-YYYYMMDD
```

Replace `YYYYMMDD` with the date, for example `20261222`.

Copy the `bazarr` service from [`macos/compose.yaml`](../macos/compose.yaml) into `~/media-server/compose.yaml`, or recopy the example file and put your volume names back. The service uses `lscr.io/linuxserver/bazarr:latest`, publishes port `6767`, and matches the other services' `PUID`, `PGID`, and `TZ`. Config lives in `./bazarr`. Media mounts are `/movies` and `/tv`, plus `/tv2` read-only.

Start only Bazarr. The rest of the stack keeps running:

```bash
cd "$HOME/media-server"
docker compose config
docker compose up -d bazarr
docker compose ps bazarr
```

Open Bazarr at `http://<mac-mini-ip>:6767`. Leave port `6767` off the router's forward list, the same way as Radarr, Sonarr, and SABnzbd.

### 5. Finish Bazarr in the app

On this Mac the in-app wiring is complete and verified. Bazarr v1.6.3 is reachable at `http://<mac-mini-ip>:6767`. The same settings can be saved in the UI or with `POST /api/system/settings`. Keep API keys in Bazarr. Write them in notes as `<RADARR_API_KEY>` and `<SONARR_API_KEY>`.

1. Open `http://<mac-mini-ip>:6767` and complete Bazarr's first-run screens if they still appear.
2. Connect Radarr and Sonarr on the Compose network. SSL stays off. Use the Docker service names:

| App | Host | Port | SSL | API key |
| --- | --- | --- | --- | --- |
| Radarr | `radarr` | `7878` | Off | `<RADARR_API_KEY>` |
| Sonarr | `sonarr` | `8989` | Off | `<SONARR_API_KEY>` |

3. Enable English (`en`). Create a basic **English** `.srt` language profile (`profileId: 1`, hearing-impaired off, forced off) and set it as the default profile for both Movies and Series.
4. Enable the free providers that need no account: `supersubtitles` and `tvsubtitles`. A free OpenSubtitles.com or Subdl account in Bazarr is an optional later upgrade for higher hit rates. Provider credentials stay in Bazarr.

Bazarr and Radarr both mount the movie folder at `/movies`. Bazarr and Sonarr both mount the writable TV folder at `/tv`. Those shared container paths mean Bazarr does not need a path map for the writable libraries. `/tv2` stays read-only, so Bazarr cannot save subtitle files for shows that still live on the NTFS disk.

### 6. Verify the stack

Starting only Bazarr left the other containers running. On this Mac, `bazarr`, `radarr`, `sonarr`, `sabnzbd`, and `seerr` were up, and none of the existing containers had been restarted. Seerr is still outside [`macos/compose.yaml`](../macos/compose.yaml); this Mac runs it as a separate container on port `5055`.

```bash
cd "$HOME/media-server"
docker compose ps
curl -sS -o /dev/null -w "%{http_code}\n" http://localhost:32400/identity
```

Plex `http://localhost:32400/identity` returned HTTP 200.

## Remote access

Plex remote access on this server is a manual forward of TCP port **32400**.

1. Keep `<mac-mini-ip>` stable with the DHCP reservation from [Hardware and networking](#hardware-and-networking).
2. On the router, forward external TCP `32400` to `<mac-mini-ip>` port `32400`.
3. In Plex: **Settings → Remote Access**. Enable remote access, check **Manually specify public port**, and set `32400`.
4. In **Settings → Network → LAN Networks**, list your home subnet so Plex treats those clients as local. For a LAN numbered `192.168.1.x`, that value is `192.168.1.0/24`. Use the prefix your network actually uses.

Leave Radarr (`7878`), Sonarr (`8989`), SABnzbd (`8080`), and Bazarr (`6767`) off the router's forward list. Use them from the LAN, or through a VPN you already trust. This guide does not publish those interfaces.

If the Mac firewall is on, allow incoming connections for **Plex Media Server**.

## Move a library onto the Mac

The [Ubuntu option](ubuntu.md) keeps its stack in `/opt/media-server`. This section copies that project onto the Mac, places Plex's data where the native app reads it, and repoints libraries at `/Volumes`. Leave `/opt/media-server` on the Ubuntu machine until the Mac plays the library. Make your own archive first if you want a packed rollback in addition to that copy.

Watch history comes along when the Plex data directory is copied. Scan the new `/Volumes` folders before you empty library trash, so Plex can match existing items and then drop the stale paths.

### 1. Stop the Ubuntu stack

On the Ubuntu host, from `/opt/media-server`:

```bash
sudo docker compose down
```

Leave that directory in place until the Mac plays the library. Stop Plex on the Ubuntu machine once you are done testing. Two Plex servers with the same libraries should not run together. On the Mac, do not start a `linuxserver/plex` container beside the native app. Both want port 32400.

### 2. Move the disks

Shut the enclosure down, connect it to the Mac, and check that each volume mounted:

```bash
ls /Volumes
```

Spotlight and `pmset` are already covered above. Apply them before a large library scan if you can.

### 3. Copy the Compose project

Copy over SSH. Replace `<user>` and `<ubuntu-host>`. Skip Plex's `Cache` directory; it is large, and Plex rebuilds it.

```bash
rsync -a \
  --exclude 'plex/Library/Application Support/Plex Media Server/Cache/' \
  '<user>@<ubuntu-host>:/opt/media-server/' \
  "$HOME/media-server-import/"
```

That tree contains API keys, the Plex database, and provider settings. Keep it outside this git repository.

### 4. Place Plex data in the native location

Quit **Plex Media Server** first. The linuxserver layout on disk is `plex/Library/Application Support/Plex Media Server`. The Mac app reads `~/Library/Application Support/Plex Media Server`.

```bash
src="$HOME/media-server-import/plex/Library/Application Support/Plex Media Server"
dest="$HOME/Library/Application Support/Plex Media Server"
mkdir -p "$HOME/Library/Application Support"
if [ -d "$dest" ]; then
  mv "$dest" "$HOME/Library/Application Support/Plex Media Server.pre-migration"
fi
mv "$src" "$dest"
```

The `if` keeps a data directory created by an early first launch. It moves that directory aside instead of deleting it.

### 5. Place Radarr, Sonarr, and SABnzbd data

```bash
mkdir -p "$HOME/media-server/downloads"
mv "$HOME/media-server-import/radarr" "$HOME/media-server/radarr"
mv "$HOME/media-server-import/sonarr" "$HOME/media-server/sonarr"
mv "$HOME/media-server-import/sabnzbd" "$HOME/media-server/sabnzbd"
cp /path/to/this/repo/macos/compose.yaml "$HOME/media-server/compose.yaml"
```

Edit the copied Compose file's `/Volumes/<Drive>` placeholders. Keep [`ubuntu/compose.yaml`](../ubuntu/compose.yaml) on the Ubuntu machine. Its host paths (`/mnt/media/...`, `/srv/data/downloads`) and its Plex service are for that option.

The Ubuntu project does not include Bazarr. After Compose starts, add the `bazarr` service from [`macos/compose.yaml`](../macos/compose.yaml) if it is not already in the copied file, then finish [Plex scans after imports, and Bazarr](#plex-scans-after-imports-and-bazarr).

Then:

```bash
cd "$HOME/media-server"
docker compose config
docker compose up -d
```

### 6. Repoint libraries and fix paths

**Plex.** Edit each library and replace folder paths with the `/Volumes/<Drive>` paths. The native app cannot use `/movies` or `/tv`. Scan, play an item you had already watched, and confirm the watch state is still there. Then empty trash so items that still point at `/movies` or `/tv` drop off. Emptying trash before the new scan finishes can drop history with the unmatched items.

Claim the Mac as its own Plex server, and leave the Ubuntu Plex stopped while you test. When you will not start that Plex again, remove the Ubuntu server under Plex **Settings → Authorized Devices**.

**Radarr and Sonarr.** `/movies` and `/tv` can stay if the new Compose file uses those container paths. Replace leftover host paths and Windows paths such as `D:\Media\...` with `/movies`, `/tv`, or `/tv2`. Point series that live on the NTFS disk at `/tv2`. Point the download client at `http://<mac-mini-ip>:8080`, and update SABnzbd's `host_whitelist` as in [Wire the apps together](#wire-the-apps-together). Then add the Plex Connect notifications in [Plex scans after imports, and Bazarr](#plex-scans-after-imports-and-bazarr).

**Credentials.** An import-list credential (Trakt, on this server) had expired in Sonarr and Radarr. Generate a new one in each app. Store it there, not in git.

After playback looks right, the import tree at `~/media-server-import` is only a second copy of those secrets. Delete it when you are finished with it, or keep it somewhere outside the repo.

## Optional apps

These are not in [`macos/compose.yaml`](../macos/compose.yaml). Add them to this Compose project if you want them. The Ubuntu file omits them too. This Mac already runs Seerr as a separate container on port `5055`.

| App | Port |
| --- | --- |
| Seerr | `5055` |
| Tautulli | `8181` |
| Homarr | `7575` |
| Uptime Kuma | `3001` |

Portainer is not part of this option. OrbStack is the Docker runtime and UI. The Ubuntu option also leaves Portainer out of its Compose file; install it there separately if you want that UI.

## Gotchas

- **Built-in Ethernet failed.** `en0` does not carry this Mac. Use the USB 5GbE adapter, with Wi-Fi off, and pin `<mac-mini-ip>` with a DHCP reservation. Wake-on-LAN still depends on that adapter honoring magic packets.
- **Privacy prompts.** macOS asks before OrbStack can read protected home folders such as Desktop and Documents. If you dismiss the prompt, a bind mount into your home directory can hang while the container is created. Accept the prompt. `~/media-server` is under your home directory. Media on `/Volumes` still has to be mounted first.
- **No `timeout` command.** macOS does not ship GNU `timeout`. A command copied from Ubuntu that calls `timeout` fails with `command not found`. Remove it, or use `gtimeout` from GNU coreutils if you install that separately.
- **Old Windows paths.** After the config copy, Sonarr still had paths such as `D:\Media\...`. Change those series and root folders to `/tv` or `/tv2`. Ubuntu host paths (`/mnt/media/...`) need the same pass in Radarr and Sonarr.
- **Expired import-list credential.** The Trakt import list in Sonarr and Radarr had expired. Refresh it in each app. The new credential stays in the app config, which is gitignored and should remain outside this repo.
- **New files missing from Plex.** Docker writes onto the external drives do not reliably raise macOS FSEvents, so Plex can miss an import until a scan. Keep the Radarr and Sonarr Plex connections enabled, and leave the hourly library scan on. See [Plex scans after imports, and Bazarr](#plex-scans-after-imports-and-bazarr).
- **Subtitles on the NTFS disk.** `/tv2` is read-only. Bazarr can search those shows and cannot write `.srt` files beside them.

## Day to day

```bash
cd "$HOME/media-server"
docker compose ps
docker compose logs --tail=100
docker compose pull
docker compose up -d
```

Plex updates through the Mac app, not through Compose. Quit Plex before you replace files in `~/Library/Application Support/Plex Media Server`. Back up `radarr/`, `sonarr/`, `sabnzbd/`, `bazarr/`, and the Plex data directory before image upgrades. Those copies contain secrets.

Image tags in the example are `latest`. Pin a build you have tested if you want a quieter upgrade.

The [README disclaimer](../README.md#disclaimer) applies here. Use the software within the law and the terms of the services you connect.

## Related pages

- [Example Compose file](../macos/compose.yaml)
- [README](../README.md)
- [Ubuntu guide](ubuntu.md) and [Ubuntu Compose file](../ubuntu/compose.yaml)
- [Ubuntu storage and permissions](storage-and-permissions.md)
- [Application connections](application-connections.md)
- [Operations and troubleshooting](operations-and-troubleshooting.md)
- [Security and publishing](security-and-publishing.md)
