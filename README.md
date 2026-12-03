# Resonus Web

A web port of [Resonus](https://github.com/juananzzz/resonus), packaged
as a Docker app. Desktop and mobile layouts, browser playback, lyrics, playlists,
local-folder import and offline downloads.

## Quick start

[Original Resonus README](https://github.com/Sushil2700/resonus-web-port/tree/main/app)
---
You can use music.app.sushil.co.uk, for a quick already hosted solution.
---

Requires Docker Engine with the Compose plugin and an existing Navidrome or
OpenSubsonic server. Download/clone this repository, and run the docker compose:

Clone and navigate
```sh
git clone https://github.com/Sushil2700/resonus-web-port.git
cd resonus-web-port
```
```sh
cp .env.example .env
# Edit .env: set MUSIC_SERVER_URL to your music server's address.
docker compose up -d --build
```

Opens on port 8080 **http://localhost:8080**.

`MUSIC_SERVER_URL` is resolved inside Docker: for example `http://192.168.1.20:4533`

## On your server

Serve Resonus at the **root of an HTTPS domain**, using your existing reverse
proxy. A host-based Caddy example is in [deploy/Caddyfile.example](deploy/Caddyfile.example).
Keep the default localhost binding for a proxy on the host. If your proxy is
another container, attach both to a shared Docker network and proxy to
`resonus:8080`; container localhost does not reach the host.

HTTPS (or localhost for testing) is required for browser storage, offline audio
and the SQLite worker. Plain HTTP at a remote IP is insufficient. Preserve the
Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy response headers.
For local testing from another machine, an SSH tunnel also works:

```sh
ssh -L 8080:127.0.0.1:8080 user@your-server
# Then open http://localhost:8080 on your own computer.
```

`PORT` changes the host port; `BIND_ADDRESS` controls the listening interface.
The container always listens on 8080. Configuration changes need no rebuild:
edit `.env` and run `docker compose up -d --force-recreate`.

## Credits and license

Based on Resonus `7005f0ddd4fc462a4795113acd3508017831bb96` (app version 0.8.7).
Original source, authorship and notices are preserved under `app/`.
This distribution adds the web adapters, desktop layout and Docker packaging;
it is not an official upstream release. GPL-3.0-or-later; see [LICENSE](LICENSE)
and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
Desktop styling was informed by [unslop by Damir Sokolovsky](https://github.com/heydamir/unslop)
(CC BY 4.0). Publish this whole directory as the repository root, including
source and license files. Build artifacts, local environment files, dependencies
and the original checkout's Git history are excluded.
