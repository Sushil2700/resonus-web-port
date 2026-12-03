
## Downloads and sharing

Offline downloads and exporting audio files are available subject to your
server's permissions. Playlist sharing uses the server's own public links and
player. Navidrome profiles offer **Allow downloads** when creating a share.
Playlist visibility is controlled by **Edit playlist → Public playlist**, as
in upstream Resonus. The personal listen-only policy, domain rewriting, custom
guest player and “Save to my playlists” guest flow are removed.

For Navidrome sharing, enable `ND_ENABLESHARING=true` on **Navidrome** and set
`ND_SHAREURL` to your externally reachable **Navidrome origin**, for example
`https://navidrome.example.com` (include its base path if applicable). It must
serve Navidrome's own share pages; do not point it at this Resonus frontend.
See [Navidrome configuration](https://www.navidrome.org/docs/usage/configuration-options/).
The Resonus proxy exposes API routes, not Navidrome's public website.
Other Subsonic servers decide their own sharing capabilities; Jellyfin has no
equivalent share endpoint.

## Storage and updates

Profiles, credentials, settings and downloaded audio live in each browser's site
storage. Clearing site data removes them; changing the website origin starts a
new browser library. Music and server playlists stay on your music server. This
frontend needs no Docker data volume. Back up your music server separately.

After pulling a new release, run `docker compose up -d --build` again.
Use `docker compose ps` and `docker compose logs --tail=100` to inspect startup;
`docker compose down` stops this frontend. The health check checks the frontend,
not backend availability. A 502 on sign-in usually means `MUSIC_SERVER_URL`
cannot be reached from the container.

Additional profiles may connect directly to other server URLs, including Jellyfin
and Ampache, using upstream adapters. Those servers need HTTPS and appropriate
browser CORS support; the bundled proxy is for root-hosted Navidrome/OpenSubsonic.
Native features such as Android Auto, widgets, casting and the Android equalizer
are unavailable. Browser codec support, storage quotas and background playback
limits vary by browser; native gapless playback is not guaranteed.

## System media controls

Quick settings, lock-screen controls and media keys can control play/pause and
previous/next tracks through the browser's Media Session API. Skipping follows
the same queue and previous-track restart preference as the in-app buttons.
Track metadata and seeking are also supported. The controls shown depend on
the browser and operating system; reload the app after updating.

The web audio patch in `app/scripts/apply-web-patches.cjs` connects track-skip
actions to the existing queue handlers in both expo-audio's source and compiled
web entry. The browser regression test checks next/previous, restart, seeking,
pause/resume and clearing the session when stopped using synthetic audio.
It does not inspect a physical phone's quick-settings panel.

## Development and validation

```sh
docker build --target test -t resonus-web-tests .
cd app
npm ci
npm run typecheck
npm test
npm run build:web
npx playwright install chromium
# With the container running at localhost:8080:
node web-tests/smoke.cjs
node web-tests/sharing.cjs
node web-tests/media-session.cjs
```

Local npm installation needs Node 24 and `patch`. Browser tests accept
`RESONUS_TEST_URL` and optional `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH`.
Tests use synthetic data and mocked accounts. The local-folder test additionally
requires a fixture music folder at `/tmp/resonus-fixture`.

## Publishing

To release this on GitHub, use this directory as a new repository's root.
The checks workflow builds and tests the app. Pushing a version tag such as
`v1.0.0` runs the image workflow, publishing amd64/arm64 images to
`ghcr.io/<owner>/<repository>:1.0.0` and `:latest`; a manual run publishes `:edge`.
Make the GitHub package public if you want anonymous pulls. Consumers can then
replace `build: .` and the local `image:` in Compose with that published image.
No image or repository has been published as part of preparing this folder.
