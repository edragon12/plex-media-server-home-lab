# Security and GitHub publishing checklist

Both options are public examples with placeholders only. The [Mac mini guide](macos-mac-mini.md) pairs with [`macos/compose.yaml`](../macos/compose.yaml). The [Ubuntu guide](ubuntu.md) pairs with [`ubuntu/compose.yaml`](../ubuntu/compose.yaml).

- Review every file before publishing to a **public** GitHub repository.
- Do not commit application configuration folders, API keys, passwords, credentials, certificates, `.env`, database files, SSH keys, or download/media contents.
- This repository contains only the example Compose files and documentation, not private service settings.
- Docker daemon access and membership in the `docker` group effectively provide root-level host control; don't give AI agents unrestricted Docker socket access.
- Keep management UIs and download clients restricted to your trusted network or a properly secured remote-access solution. Do not blindly forward ports to the internet.
- Ubuntu example IDs are `PUID=1000` and `PGID=1000`. The Mac example uses `PUID=501` and `PGID=20`. Verify either pair with `id` on the machine that will run the containers.
- The Mac Plex account token lives in the defaults domain `com.plexapp.plexmediaserver` and in `Preferences.xml` under the Plex data directory. Never commit `defaults` output, that domain dump, or the data directory.
- Radarr and Sonarr store that same Plex token in their Connect settings. Bazarr stores Radarr and Sonarr API keys. Keep `radarr/`, `sonarr/`, `sabnzbd/`, and `bazarr/` out of git. In docs and commands, write the token as `<PLEX_TOKEN>`.
- Both Compose files use mutable `latest` tags; review updates before deployment.
- Portainer is optional on Ubuntu and is not in the Compose file. The Mac option uses OrbStack.

## Suggested publication workflow

```bash
git init
git add README.md ubuntu/ macos/ docs/ .gitignore .env.example LICENSE
git status
git commit -m "Document Mac mini and Ubuntu media server options"
```

Create an empty repository on GitHub, then follow the remote-add and push commands GitHub displays for that repository. Before the first push, review `git diff --cached` for anything sensitive. Clone instructions in the Ubuntu guide use `https://github.com/<you>/<repo>.git` so they stay valid if the repository is renamed.
