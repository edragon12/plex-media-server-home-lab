# Security and GitHub publishing checklist

The [Mac mini guide](macos-mac-mini.md) and [`macos/compose.yaml`](../macos/compose.yaml) describe the current server. The Ubuntu pages and the root [`compose.yaml`](../compose.yaml) are the original setup. Both are public examples with placeholders only.

- Review every file before publishing to a **public** GitHub repository.
- Do not commit application configuration folders, API keys, passwords, credentials, certificates, `.env`, database files, SSH keys, or download/media contents.
- This repository contains only the verified Compose configuration and documentation, not private service settings.
- Docker daemon access and membership in the `docker` group effectively provide root-level host control; don't give AI agents unrestricted Docker socket access.
- Keep management UIs and download clients restricted to your trusted network or a properly secured remote-access solution. Do not blindly forward ports to the internet.
- `PUID=1000`, `PGID=1000`, and the Ubuntu host paths are deployment-specific. The Mac example uses `PUID=501` and `PGID=20`. Verify either pair with `id` on the machine that will run the containers.
- The Mac Plex account token lives in the defaults domain `com.plexapp.plexmediaserver` and in `Preferences.xml` under the Plex data directory. Never commit `defaults` output, that plist-style domain, or the data directory.
- `compose.yaml` and `macos/compose.yaml` use mutable `latest` tags; review updates before deployment.
- Portainer's configuration was not supplied, so it is intentionally excluded rather than guessed.

## Suggested publication workflow

```bash
git init
git add README.md compose.yaml macos/ docs/ .gitignore .env.example LICENSE
git status
git commit -m "Document the Mac mini media server and the legacy Ubuntu stack"
```

Create an empty repository on GitHub, then follow the remote-add and push commands GitHub displays for that repository. Before the first push, review `git diff --cached` for anything sensitive.
