# Ubuntu media server

Option B in this repository: **Plex**, **Radarr**, **Sonarr**, and **SABnzbd** all run from one Docker Compose file on Ubuntu. Plex uses the host network. The other three apps publish their web ports and talk to SABnzbd on the Compose network.

Option A runs Plex as a native Mac app and Radarr, Sonarr, SABnzbd, and Bazarr under OrbStack. See the [Mac mini guide](macos-mac-mini.md) and [README](../README.md).

Adapt paths, permissions, and application settings to your server. The Compose file is [`ubuntu/compose.yaml`](../ubuntu/compose.yaml). Copy it to `/opt/media-server/compose.yaml`.

> **Before you begin:** This is a documented working configuration, **not** a one-click installer. You must adapt storage paths, permissions, and application settings to your server. Portainer is optional and is not included in this Compose file.

## What each application does

| Application | Role | Local web address |
| --- | --- | --- |
| **Plex** | Organizes and streams your personal media library (container on this Ubuntu stack) | `http://SERVER_IP:32400/web` |
| **Radarr** | Organizes your movie library | `http://SERVER_IP:7878` |
| **Sonarr** | Organizes your TV library | `http://SERVER_IP:8989` |
| **SABnzbd** | Download client for a provider you configure | `http://SERVER_IP:8080` |

Replace `SERVER_IP` with the LAN IP of **your** Ubuntu server. Keep management interfaces private; do not forward these ports directly to the internet.

On this stack, Plex is a container. The four rows above are the services in [`ubuntu/compose.yaml`](../ubuntu/compose.yaml). Seerr (port 5055), Tautulli (8181), Homarr (7575), and Uptime Kuma (3001) are optional and are not in the file. Portainer is an optional Docker UI and is not in the file either. The Mac option uses OrbStack, includes Bazarr, and also omits those optional apps.

## Prerequisites — what you need before starting

### Hardware and software

- **Ubuntu server:** A spare PC, mini PC, or server running a supported Ubuntu release, with an administrator account that can use `sudo`.
- **Storage:** Enough free space for your movies, TV shows, application settings, and downloads. You should know where your drives or network shares are mounted.
- **Network:** A reliable home network connection and your server's local IP address. Internet access is needed to download container images and complete initial setup.
- **Docker Engine and Docker Compose:** You will install these in Step 1 using the [official Docker Ubuntu guide](https://docs.docker.com/engine/install/ubuntu/).
- **Git (recommended):** Helpful for cloning this repository; alternatively, download the Compose file manually.

### Accounts, services, and initial setup

To get the **complete media-management workflow** working, you'll need to set up all four applications plus a compatible download source. The applications run on your own server; they do **not** all require separate accounts on their official websites.

| Application or service | What you need before the system is fully functional |
| --- | --- |
| **[Plex](https://www.plex.tv/)** | Create a Plex account to sign in and claim/configure your Plex server. A free account is sufficient to get started; certain features may require a paid plan. |
| **[Radarr](https://radarr.video/)** | Install and configure the Radarr container, movie root folder, download client, and any compatible indexers. **No Radarr website account is required.** |
| **[Sonarr](https://sonarr.tv/)** | Install and configure the Sonarr container, TV root folder, download client, and any compatible indexers. **No Sonarr website account is required.** |
| **[SABnzbd](https://sabnzbd.org/)** | Install and configure the SABnzbd container and connect it to your Usenet provider. **No SABnzbd website account is required.** |
| **Usenet provider** | **An account with a Usenet provider** is required if you want SABnzbd to download from Usenet. Have its server address, port, username/password, and SSL settings ready. This may require a paid subscription. |
| **Indexers** | Set up compatible indexers for Radarr and Sonarr. Depending on the indexer, registration, an API key, or a subscription may be required. |
| **[Portainer](https://www.portainer.io/)** | Optional graphical Docker management. This Compose file does not deploy it. The Mac option uses OrbStack as its Docker UI. |

**Important:** Docker Compose installs and starts the Plex, Radarr, Sonarr, and SABnzbd **containers**, but you must still open their web interfaces and complete each application's setup. You do not need to register a separate online account with Radarr, Sonarr, or SABnzbd.

**Before proceeding:** Create your Plex account, identify your storage folders, and have your Usenet provider credentials and any indexer details ready if you plan to use those services. Never commit passwords or API keys to GitHub.

The example uses `PUID=1000`, `PGID=1000`, and `TZ=America/Chicago`. Verify your own values before deploying.

## Step 1 — Prepare Ubuntu

Update your server:

```bash
sudo apt update
sudo apt upgrade -y
```

Install **Docker Engine** and the **Docker Compose plugin** by following the [official Docker installation guide for Ubuntu](https://docs.docker.com/engine/install/ubuntu/). It covers supported Ubuntu releases and the correct package repository.

Verify the installation:

```bash
sudo docker --version
sudo docker compose version
```

Commands below use `sudo docker` so they work without adding your account to the Docker group. **Docker access is effectively root-level access**, so grant it only to trusted users.

## Step 2 — Prepare your storage

This example uses these **host paths**:

| Purpose | Example host path |
| --- | --- |
| Movies | `/mnt/media/movies/Media/Movies` |
| TV shows | `/mnt/media/tv/Media/TV Shows` |
| Downloads | `/srv/data/downloads` |

**You do not need to use those exact paths.** For a simple fresh-server example, you could create:

```bash
sudo mkdir -p /srv/media/movies /srv/media/tv /srv/data/downloads
```

Make sure your storage is mounted and writable by the account your containers use. Check its user and group IDs with:

```bash
id
ls -ld /srv/media/movies /srv/media/tv /srv/data/downloads
```

Do not blindly change ownership of an existing library or network share. See [Storage and permissions](storage-and-permissions.md) for more detail.

## Step 3 — Get the configuration

Create a dedicated directory:

```bash
sudo mkdir -p /opt/media-server
```

Download the repository's [compose.yaml](../ubuntu/compose.yaml) and place it at `/opt/media-server/compose.yaml`, or clone the repository and copy that file into your project directory.

For example, with Git installed:

```bash
git clone https://github.com/<you>/<repo>.git
sudo cp <repo>/ubuntu/compose.yaml /opt/media-server/compose.yaml
```

Open the file for editing:

```bash
sudo nano /opt/media-server/compose.yaml
```

**Change the host-side paths** in the `volumes` entries to your actual folders. If you used the example directories in Step 2:

- Replace `/mnt/media/movies/Media/Movies` with `/srv/media/movies`.
- Replace `/mnt/media/tv/Media/TV Shows` with `/srv/media/tv`.
- Leave `/srv/data/downloads` unchanged.

Keep the **container-side paths** (`/movies`, `/tv`, and `/downloads`) as they are. Those are the paths the applications will use internally.

Check `id` and update `PUID`/`PGID` if your user IDs differ. Adjust `TZ` to your time zone.

**Important:** The supplied Plex configuration has read-only media mounts and `restart: "no"`. Plex will not automatically restart after a reboot. Radarr, Sonarr, and SABnzbd use `restart: unless-stopped`. Review that restart policy before you count on Plex coming back after a reboot.

## Step 4 — Validate and start the containers

```bash
cd /opt/media-server
sudo docker compose config
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

The `config` command should complete without errors. If a media mount is missing, verify its path before starting. Plex explicitly requires its host media folders to exist.

The first download may take several minutes depending on your connection.

## Step 5 — Open the web interfaces

Find your Ubuntu server's local IP address:

```bash
hostname -I
```

Then, from a browser on the same trusted network, open the URLs in the table above.

If a page does not load, check `sudo docker compose ps`, container logs, and your host firewall rules. Plex uses host networking in this example; the other three services publish ports `7878`, `8989`, and `8080`.

## Step 6 — Connect the applications

1. Complete SABnzbd's first-run setup with your own provider and download configuration.
2. In **Radarr**, use `/movies` as the root folder. Add SABnzbd as a download client, using host `sabnzbd`, port `8080`, and the SABnzbd API key.
3. In **Sonarr**, use `/tv` as the root folder and connect SABnzbd similarly.
4. In **Plex**, add a Movies library pointing to `/movies` and a TV library pointing to `/tv`.

Configure download categories and library scanning to suit your setup. See the [application connections guide](application-connections.md) for more details.

## Step 7 — Verify everything works

Check container status:

```bash
cd /opt/media-server
sudo docker compose ps
```

View recent logs:

```bash
sudo docker compose logs --tail=100
```

Confirm that Plex sees your libraries, Radarr/Sonarr can access their media folders, and the download client writes to the shared `/downloads` path. Do not assume file imports or hardlinks will work across separate storage filesystems without testing.

## Everyday maintenance

```bash
cd /opt/media-server

# Check status
sudo docker compose ps

# View recent logs
sudo docker compose logs --tail=100

# Stop services (preserves application config directories)
sudo docker compose down

# Start services
sudo docker compose up -d
```

To update images, **back up your application settings first**, review upstream release notes, then run:

```bash
sudo docker compose pull
sudo docker compose up -d
```

The Compose file uses mutable `latest` tags. Pin tested versions if you want reproducible deployments.

## Further reading

- [Storage and permissions](storage-and-permissions.md)
- [Application connections](application-connections.md)
- [Operations and troubleshooting](operations-and-troubleshooting.md)
- [Security and publishing](security-and-publishing.md)
- [Mac mini guide](macos-mac-mini.md)

This Compose example does not configure hardware transcoding, a firewall, remote access, a VPN, or indexers. The disk paths in the file are examples. The [Mac mini guide](macos-mac-mini.md) covers that option's disks, power settings, and Plex remote access on port 32400. The Plex account token stays off this public repo. The [README disclaimer](../README.md#disclaimer) applies here.

## Architecture

Plex uses the host network. Radarr, Sonarr, and SABnzbd share the Compose network. On the [Mac mini option](macos-mac-mini.md), Plex is the native app and is absent from [`macos/compose.yaml`](../macos/compose.yaml). That Mac file also runs Bazarr. Radarr and Sonarr notify Plex after imports, and Plex scans the libraries every hour as a backup.

![Animated request-to-playback flow. Steps light up in order: a Radarr or Sonarr request, an indexer search and the SABnzbd API, the Usenet download into /downloads, import into the movie and TV folders, a Plex library scan, and streaming to clients on port 32400.](architecture-flow.gif)

Numbered arrows follow a movie or episode from the request through download, import, and playback. Blue nodes are the Compose apps, green cylinders are shared host folders, and dashed orange nodes are outside this Compose file.

<details>
<summary>Static Mermaid version</summary>

```mermaid
flowchart LR
  user{{"User<br/>external"}}
  indexers{{"Indexers<br/>external"}}
  usenet{{"Usenet provider<br/>external"}}

  subgraph host ["Ubuntu host"]
    direction LR
    subgraph net ["Docker Compose network"]
      direction TB
      radarr("Radarr<br/>port 7878")
      sonarr("Sonarr<br/>port 8989")
      sabnzbd("SABnzbd<br/>port 8080")
    end

    subgraph storage ["Shared host folders"]
      direction TB
      movies[("Movies<br/>/mnt/media/movies/Media/Movies<br/>→ /movies")]
      tv[("TV shows<br/>/mnt/media/tv/Media/TV Shows<br/>→ /tv")]
      downloads[("Downloads<br/>/srv/data/downloads<br/>→ /downloads")]
    end

    plex("Plex<br/>host network<br/>port 32400")
  end

  clients{{"TV, phone, browser<br/>external"}}

  user -->|"1) Request a movie"| radarr
  user -->|"1) Request a show"| sonarr
  radarr -->|"2) Search indexers"| indexers
  sonarr -->|"2) Search indexers"| indexers
  radarr -->|"2) Send NZB, sabnzbd:8080 API"| sabnzbd
  sonarr -->|"2) Send NZB, sabnzbd:8080 API"| sabnzbd
  usenet -->|"3) Download from Usenet"| sabnzbd
  sabnzbd -->|"3) Write completed files to /downloads"| downloads
  radarr -->|"4) Import from /downloads into /movies"| movies
  sonarr -->|"4) Import from /downloads into /tv"| tv
  movies -->|"5) Plex scans the read-only library"| plex
  tv -->|"5) Plex scans the read-only library"| plex
  plex -->|"6) Stream to clients on port 32400"| clients

  classDef app fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:2px
  classDef folder fill:#dcfce7,stroke:#166534,color:#14532d,stroke-width:2px
  classDef external fill:#ffedd5,stroke:#c2410c,color:#9a3412,stroke-width:2px,stroke-dasharray: 5 3
  class radarr,sonarr,sabnzbd,plex app
  class movies,tv,downloads folder
  class user,indexers,usenet,clients external
  style host fill:#f8fafc,stroke:#334155,stroke-width:2px
  style net fill:#eff6ff,stroke:#2563eb
  style storage fill:#f0fdf4,stroke:#16a34a
```

</details>

Plex uses the host network (`network_mode: host`) and reads `/movies` and `/tv` read-only. Radarr, Sonarr, and SABnzbd share Docker's default Compose network, where Radarr and Sonarr reach SABnzbd at `sabnzbd` port `8080`. Radarr writes `/movies`, Sonarr writes `/tv`, and all three mount `/srv/data/downloads` at `/downloads`. Each app keeps its own config directory (`./plex`, `./radarr`, `./sonarr`, `./sabnzbd`).
