# Plex Media Server Home Lab

Two ways to run the same home media server: **Plex**, **Radarr**, **Sonarr**, and **SABnzbd**. The Mac mini option also runs **Bazarr** for subtitles. Use the host you have. Each option is a documented working layout. Adapt paths, user IDs, and application settings to your machine. Leave tokens, API keys, passwords, and claim codes out of git.

## Choose an option

| | [Option A: Mac mini](#option-a-mac-mini) | [Option B: Ubuntu](#option-b-ubuntu) |
| --- | --- | --- |
| Host | Apple Silicon Mac mini | Ubuntu on a server, mini PC, or spare PC |
| Plex | Native macOS app | Container, host network, port 32400 |
| Radarr, Sonarr, SABnzbd | Docker Compose under OrbStack, plus Bazarr | Docker Compose |
| Example Compose file | [`macos/compose.yaml`](macos/compose.yaml) | [`ubuntu/compose.yaml`](ubuntu/compose.yaml) |
| Walkthrough | [Mac mini guide](docs/macos-mac-mini.md) | [Ubuntu guide](docs/ubuntu.md) |
| Project directory | `~/media-server` | `/opt/media-server` |
| Example user IDs | `PUID` 501, `PGID` 20 | `PUID` 1000, `PGID` 1000 |

**Mac mini** is the right fit when you want Plex as a normal Mac app. Login Items start it, the app updates on its own, and libraries are folders on `/Volumes`. Docker runs Radarr, Sonarr, SABnzbd, and Bazarr. Radarr and Sonarr notify Plex after imports, because macOS does not reliably notice those Docker writes on the external drives. Plex also scans the libraries every hour as a backup. The tradeoffs are macOS ones: NTFS volumes stay read-only, OrbStack needs a privacy prompt before it can bind a folder in your home directory, and GNU `timeout` is not on the system. The Mac guide includes a manual forward of Plex's port 32400.

**Ubuntu** is the right fit when you want one Compose file to start Plex and the other three apps on a headless machine. You install Docker, mount disks before the containers start, and match `PUID`/`PGID` to the account that owns the files. In the example, Plex is set to `restart: "no"`, so a reboot leaves it stopped until you start it or change that policy. Firewall rules, remote access, and any disks beyond the example paths are part of your own setup.

Moving a library from the Ubuntu layout onto the Mac is covered in the [Mac mini guide](docs/macos-mac-mini.md#move-a-library-onto-the-mac).

## Option A: Mac mini

Plex runs from `/Applications/Plex Media Server.app`. Radarr, Sonarr, SABnzbd, and Bazarr run under OrbStack. The Compose file does not define Plex.

| Application | Where it runs | Local web address |
| --- | --- | --- |
| **Plex** | Native macOS app | `http://<mac-mini-ip>:32400/web` |
| **Radarr** | OrbStack container | `http://<mac-mini-ip>:7878` |
| **Sonarr** | OrbStack container | `http://<mac-mini-ip>:8989` |
| **SABnzbd** | OrbStack container | `http://<mac-mini-ip>:8080` |
| **Bazarr** | OrbStack container | `http://<mac-mini-ip>:6767` |

`<mac-mini-ip>` stands in for the Mac's LAN address. A home LAN of that shape uses addresses like `192.168.1.x`.

- Guide: [docs/macos-mac-mini.md](docs/macos-mac-mini.md)
- Compose file: [macos/compose.yaml](macos/compose.yaml)

The guide covers hardware and networking, `pmset`, Login Items, native Plex, OrbStack, disk layout, the read-only NTFS volume at `/tv2`, Plex scans after Radarr and Sonarr imports, Bazarr, remote access on port 32400, moving a library from the Ubuntu option, and gotchas. On this Mac, Bazarr v1.6.3 is connected to Radarr and Sonarr, uses a default English `.srt` profile, and searches `supersubtitles` and `tvsubtitles`.

## Option B: Ubuntu

Plex, Radarr, Sonarr, and SABnzbd all run as containers. Plex uses the host network. The other three publish ports on the Compose network and reach SABnzbd at the hostname `sabnzbd`.

| Application | Role | Local web address |
| --- | --- | --- |
| **Plex** | Streams the library (container) | `http://SERVER_IP:32400/web` |
| **Radarr** | Movies | `http://SERVER_IP:7878` |
| **Sonarr** | TV | `http://SERVER_IP:8989` |
| **SABnzbd** | Download client | `http://SERVER_IP:8080` |

`SERVER_IP` is the Ubuntu machine's LAN address. Keep the management ports on your trusted network.

- Guide: [docs/ubuntu.md](docs/ubuntu.md)
- Compose file: [ubuntu/compose.yaml](ubuntu/compose.yaml)

The guide covers Docker install, storage paths, starting the stack, connecting the apps, day-to-day commands, and the request-to-playback diagram. Storage details, app wiring, and troubleshooting each have their own page linked from that guide.

## Optional apps

These are not in either Compose file. Add them to the project you use if you want them. Bazarr is already in [`macos/compose.yaml`](macos/compose.yaml):

| App | Port |
| --- | --- |
| Seerr | `5055` |
| Tautulli | `8181` |
| Homarr | `7575` |
| Uptime Kuma | `3001` |

Portainer is an optional Docker UI for the Ubuntu option, and it is not in [`ubuntu/compose.yaml`](ubuntu/compose.yaml). The Mac option uses OrbStack as its Docker UI.

## Security

This repository holds example Compose files and documentation. It does not hold media, application databases, API keys, or download-provider settings. The [.gitignore](.gitignore) keeps those paths out of git. Read [Security and publishing](docs/security-and-publishing.md) before you publish a copy.

## Disclaimer

This project is provided as-is for educational and personal home-lab use, with no warranty. The author and contributors are not responsible for how anyone uses it, or for any damages, data loss, or legal consequences. You are solely responsible for complying with copyright law, your Usenet provider's and indexers' terms, and the laws that apply to you. Only download and stream content you own or are legally allowed to use.

This project does not host, provide, or link to any media. Plex, Radarr, Sonarr, SABnzbd, and Bazarr are third-party projects and are not affiliated with this repository.

## License

MIT — see [LICENSE](LICENSE).
