# Connect the applications

These steps match the [Ubuntu Compose file](../ubuntu/compose.yaml). Radarr and Sonarr reach SABnzbd at the hostname `sabnzbd`. The [Mac mini guide](macos-mac-mini.md) uses a LAN address for that download client, adds a SABnzbd host whitelist, mounts a second TV folder read-only at `/tv2`, and runs Bazarr. Plex on the Mac reads `/Volumes/<Drive>` paths.

Complete each application's first-run wizard before integrating them. The exact screens can vary by release.

## SABnzbd

Open `http://SERVER_IP:8080`, configure your own authorized Usenet provider and desired download categories, and verify that completed downloads reside under the mapped `/downloads` tree. Keep the SABnzbd API key private.

## Radarr and Sonarr

Open Radarr at `http://SERVER_IP:7878` and Sonarr at `http://SERVER_IP:8989`.

- Configure SABnzbd as a download client using a reachable host address, port `8080`, and its API key. In this Compose file the applications use Docker's default project network, so `sabnzbd` is generally the appropriate hostname from Radarr/Sonarr containers.
- Choose matching categories in SABnzbd and in the corresponding app if you use categories.
- Set Radarr's root folder to `/movies` and Sonarr's to `/tv`.
- Ensure completed download paths seen by Radarr/Sonarr agree with `/downloads`. Do not add remote path mappings unless the apps actually report mismatched paths.
- Configure indexers and quality profiles according to your own services and preferences.

## Plex

Plex uses `network_mode: host` in this configuration. Open `http://SERVER_IP:32400/web` (subject to Plex's current setup and access settings). Add a Movies library rooted at `/movies` and a TV library rooted at `/tv`.

Plex sees both libraries read-only by design. Radarr and Sonarr manage media files through their writable mounts.

On Ubuntu, Plex and the other apps share the same container paths, so a library scan can see `/movies` and `/tv` directly. Configure library scanning to suit that host.

## Mac mini: Plex scans and Bazarr

On the Mac, Plex is the native app and the libraries live on `/Volumes/<Drive>`. Radarr and Sonarr write those folders from Docker as `/movies` and `/tv`. macOS FSEvents does not reliably notice those container writes on the external drives, so a finished import can sit on disk until Plex scans.

Connect each app to Plex under **Settings → Connect → Plex Media Server**, with **Update Library** enabled and paths mapped from the container path to the `/Volumes` path Plex already uses. Also enable Plex **Scan my library periodically** and keep the interval at `3600` seconds. The step-by-step settings, including the `<PLEX_TOKEN>` placeholder, are in the [Mac mini guide](macos-mac-mini.md#plex-scans-after-imports-and-bazarr).

Bazarr is in [`macos/compose.yaml`](../macos/compose.yaml) on port `6767`. On this Mac, Bazarr v1.6.3 is connected to Radarr at `radarr:7878` and Sonarr at `sonarr:8989` with SSL off, uses a default English `.srt` language profile (`profileId: 1`) for Movies and Series, and has `supersubtitles` and `tvsubtitles` enabled. The step-by-step settings are in the [Mac mini guide](macos-mac-mini.md#5-finish-bazarr-in-the-app). Keep the Plex token and the Radarr, Sonarr, and Bazarr API keys out of git.

## Portainer

Portainer is an optional Docker UI for the Ubuntu option. **No Portainer service is in the Compose file.** Install it yourself if you want it, and keep that deployment in your own notes. The Mac option uses OrbStack as its Docker UI.
