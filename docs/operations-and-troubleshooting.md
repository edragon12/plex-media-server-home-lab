# Operations and troubleshooting

Commands for the [Ubuntu option](ubuntu.md). The project directory in that example is `/opt/media-server`. Power settings, Login Items, Plex scan connections, Bazarr, and Mac gotchas are in the [Mac mini guide](macos-mac-mini.md).

Run Compose commands from the project directory (`/opt/media-server` in this example).

```bash
cd /opt/media-server
docker compose ps
docker compose logs --tail=100 plex
docker compose logs --tail=100 radarr
docker compose logs --tail=100 sonarr
docker compose logs --tail=100 sabnzbd
```

## Plex does not start after reboot

This Compose file uses `restart: "no"` for Plex. Start it manually with `docker compose up -d plex`, or deliberately revise the restart policy after considering your storage mount timing.

## Missing libraries or empty folders

Check the exact host paths and whether remote disks/shares are mounted. The example library paths contain nested `Media/Movies` and `Media/TV Shows` segments. Inspect `docker compose config` for resolved mounts. Avoid creating replacement empty directories when the real storage is offline.

## Download import errors

Confirm SABnzbd writes inside `/downloads`, that Radarr/Sonarr can see the completed files there, and that UID/GID 1000 have appropriate access. Review the application logs and category settings. Do not assume hardlinks are supported across separate filesystems.

## Port conflicts

Check whether ports `7878`, `8989`, and `8080` are already occupied. Plex uses host networking and its own service ports. Adjust only after identifying the conflict.

## Backups

Back up the **application configuration directories** (`plex/`, `radarr/`, `sonarr/`, `sabnzbd/`) and document storage mounts separately. The `.gitignore` deliberately excludes these directories because they may contain credentials, databases, and other private data. Stop or quiesce services when necessary to obtain consistent database backups.

## Updates

Image tags are `latest`, so upgrades can introduce changes. Back up configurations and review upstream release notes before `docker compose pull && docker compose up -d`. Pin tested image versions if repeatable deployments are important.

## Mac mini: new media missing from Plex

On the Mac, Radarr and Sonarr write the external drives from Docker. macOS FSEvents does not reliably report those writes, so Plex can miss a new file until a scan runs.

Check that Radarr and Sonarr each have a Plex Media Server connection with **Update Library** enabled, host `host.docker.internal`, port `32400`, and path maps from `/movies` or `/tv` to the matching `/Volumes/<Drive>` folder. Confirm Plex **Scan my library periodically** is on and the interval is `3600` seconds. From inside the Radarr container, `http://host.docker.internal:32400/identity` should return HTTP 200. The full steps are in the [Mac mini guide](macos-mac-mini.md#plex-scans-after-imports-and-bazarr).

A manual Plex library scan still works while you check those settings. Leave the Plex token out of logs you paste into git.

## Mac mini: Bazarr

Bazarr is in [`macos/compose.yaml`](../macos/compose.yaml). From `~/media-server`:

```bash
docker compose ps bazarr
docker compose logs --tail=100 bazarr
```

The web UI is `http://<mac-mini-ip>:6767`. If the container is up and the page does not load, check that port `6767` is free and that the media volumes were mounted. `/tv2` is read-only, so subtitle files cannot be written for shows that still live on the NTFS disk.

On this Mac, Bazarr v1.6.3 is connected to Radarr at `radarr:7878` and Sonarr at `sonarr:8989`, uses the default English `.srt` profile, and searches `supersubtitles` and `tvsubtitles`. If subtitles stop arriving, confirm those connections, the language profile, and the providers. See the [Mac mini guide](macos-mac-mini.md#5-finish-bazarr-in-the-app). After a Bazarr-only start on this Mac, `bazarr`, `radarr`, `sonarr`, `sabnzbd`, and `seerr` were up, the existing containers had not been restarted, and Plex `http://localhost:32400/identity` returned HTTP 200. Seerr runs outside the example Compose file.
