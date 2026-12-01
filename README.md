# Return to Moria Dedicated Server (Docker)

A self-contained Docker setup for a **The Lord of the Rings: Return to Moria** dedicated server: SteamCMD downloads the server on first start, Wine runs it, and everything lives in a persistent `./data` folder.

[![License](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Docker Hub](https://img.shields.io/docker/pulls/isyuricunha/return-to-moria)](https://hub.docker.com/r/isyuricunha/return-to-moria)
[![GHCR](https://img.shields.io/badge/GHCR-isyuricunha%2Freturn--to--mortia-blue)](https://github.com/isyuricunha/return-to-mortia/pkgs/container/return-to-mortia)

This is a personal project and is not affiliated with, endorsed by, or connected to any company or the game's developers.

## Requirements

- Docker Engine and Docker Compose v2 (`docker compose`)
- A linux/amd64 host: the server is a Windows binary run through Wine x64, so ARM hosts (Raspberry Pi, most ARM cloud VMs) are not supported
- UDP port `7777` free on the host
- Roughly 5 GB of disk for the server files plus 2 GB for the image

Tested with dedicated server build 21872765 (patch 1.6.7) on Wine 11.

## Quick start

Using the prebuilt image (recommended):

```bash
cp .env.example .env
# edit .env: at least PUID/PGID and WORLD_NAME
docker compose -f docker-compose.dockerhub.yml up -d
```

Docker Hub serves `isyuricunha/return-to-moria`, GitHub Container Registry serves `ghcr.io/isyuricunha/return-to-mortia`; use `docker-compose.ghcr.yml` for the GHCR variant, or `docker-compose.yml` to build the image locally with `docker compose up -d --build`.

On first start the container downloads SteamCMD and the dedicated server (about 3.5 GB) into `./data`, which takes several minutes. Follow it with `docker compose logs -f`. When the world generation finishes, the server listens on UDP `7777` and players join through the in-game browser or by IP.

## Configuration

The container reads `.env` (create it from `.env.example`). When `WORLD_NAME`, `SERVER_PASSWORD` or `DIFFICULTY` are set, the entrypoint writes those values into `MoriaServerConfig.ini` at startup; leave them empty to manage the ini file by hand.

| Variable | Default | Purpose |
| --- | --- | --- |
| `PUID` / `PGID` | `1000` | Host user/group that owns `./data` |
| `WORLD_NAME` | `Return to Moria Dedicated Server` | `[World] Name` in the ini |
| `SERVER_PASSWORD` | empty | `[Main] OptionalPassword` in the ini |
| `DIFFICULTY` | `normal` | `[World.Create] Difficulty.Preset` in the ini |
| `SRCDS_APPID` | `3349480` | Dedicated server app id on Steam |
| `AUTO_UPDATE` | `1` | Update the server on every start |
| `INSTALL_FLAGS` | empty | Extra flags passed to `app_update` |
| `STEAM_VALIDATE` | `0` | `1` adds `validate` (slower, repairs broken installs) |
| `STEAM_USER` / `STEAM_PASS` / `STEAM_AUTH` | empty | Steam login; empty means anonymous |
| `EOS_AUTH_TYPE` / `EOS_AUTH_LOGIN` / `EOS_AUTH_PASSWORD` | empty | Epic Online Services auth; set all three or none |
| `EOS_ARTIFACT_NAME_OVERRIDE` | empty | Override the EOS artifact name |
| `ADVERTISE_PORT` | empty | Explicit advertise port in the ini |
| `SERVER_EXTRA_ARGS` | empty | Extra arguments appended to the server command line |
| `WINETRICKS_RUN` | `vcrun2022` | Winetricks verbs applied to the Wine prefix |
| `WINETRICKS_FORCE` | `0` | Re-run the verbs even if the marker matches |
| `WINEDEBUG` | `-all` | Wine debug channels |
| `XVFB_DISPLAY` / `XVFB_SCREEN` / `XVFB_RESOLUTION` | `:99` / `0` / `1280x1024x24` | Xvfb display for the Wine prefix |

Without EOS variables the server still runs; players join by IP and port (or the in-game browser), and cross-platform play works.

## Day-to-day operations

```bash
docker compose -f docker-compose.dockerhub.yml up -d      # start
docker compose -f docker-compose.dockerhub.yml logs -f    # follow logs
docker compose -f docker-compose.dockerhub.yml down       # stop
```

- Server files, config and saves live in `./data` and survive container recreation. The server binary is at `./data/Moria/Binaries/Win64/MoriaServer-Win64-Shipping.exe`.
- Edit `MoriaServerConfig.ini`, `MoriaServerPermissions.txt` and `MoriaServerRules.txt` with the container stopped, then start it again.
- Backups: stop the container, then `tar -czf return-to-moria-backup.tar.gz data`.
- Forcing a repair: set `STEAM_VALIDATE=1` and restart; set it back to `0` afterwards.
- Rebuilding the image: `docker compose build --no-cache`.

## How it works

The entrypoint runs four phases on every start:

1. Install SteamCMD into `./data/steamcmd` (first start) and update the server files from app `3349480`.
2. Prepare the Wine prefix (`wineboot` plus the `WINETRICKS_RUN` verbs, skipped when the marker matches).
3. Generate `MoriaServerConfig.ini` if it does not exist and apply the env values with `crudini`.
4. Start Xvfb and launch `MoriaServer-Win64-Shipping.exe` through Wine.

## Troubleshooting

- **First start takes a long time**: normal, the server download is about 3.5 GB.
- **SteamCMD fails with `state is 0x602`**: late 2026 SteamCMD builds fail the staging phase when the platform type is forced with `@sSteamCmdForcePlatformType windows`; the download reaches 100% and the job dies. This entrypoint no longer forces the platform type and the server installs fine without it. If you are on an old image, rebuild or pull the latest one.
- **`wine64: command not found`**: Wine 11 removed the `wine64` loader. This entrypoint falls back to the single `wine` loader automatically; rebuild or pull the latest image.
- **Permission errors in `./data`**: set `PUID`/`PGID` to match your host user (`id -u`, `id -g`) and restart.

## What it does not do

It runs one dedicated server per container and exposes no web panel, user management or scheduled restarts. The server has no native Linux build, which is why Wine is involved at all.

## Publishing images

A GitHub Actions workflow publishes images to Docker Hub and GHCR on every push to `main` (and on `workflow_dispatch`). It creates an annotated tag automatically: default bump is `patch`, add `#minor` or `#major` in the commit message to change it. The GitHub Release title is the commit subject and the body is the commit body.

Repository variables: `DOCKERHUB_IMAGE` (required, for example `mydockeruser/return-to-moria`), `IMAGE_NAME` (optional, defaults to `return-to-moria`), `GHCR_IMAGE` (optional, defaults to `ghcr.io/<owner>/<IMAGE_NAME>`). Repository secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` (required for Docker Hub). GHCR publishing uses the built-in `GITHUB_TOKEN` with `packages: write`.

## License

This project is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0). See [LICENSE](LICENSE).

## Author

**Yuri Cunha**

- Website: [yuricunha.com](https://yuricunha.com)
- GitHub: [@isyuricunha](https://github.com/isyuricunha)
- Contact: me@yuricunha.com
