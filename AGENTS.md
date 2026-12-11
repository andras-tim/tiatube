# tiaTube - agent instructions

## Repo overview

tiaTube saves videos, music and photos from the page the user is watching. Since version 3 it lets the user's
browser do as much of the work as possible: a bookmarklet finds the media, the tiaTube window saves it, and a
small server muxes and transcodes with ffmpeg only where a browser cannot. The plan with the reasoning:
`.claude/plans/2026-11-15-client-side-revamp.md`.

| path | what |
|---|---|
| `sites.json` | the sites: key, name, logo word, color, hosts |
| `server/` | Go service; embeds the web files |
| `web/shared/` | what the bookmarklet and the window share: the message protocol, the sites, bytes |
| `web/bookmarklet/` | `core/tiaweb.js` (the base class), `core/capture.js` (media for the server), `sites/` (subclasses) |
| `web/page/` | the tiaTube window: `main.js` (form, messages), `flows/` (server, post, web), `parts.js` (per site) |
| `web/install/` | install page, over the blurred old page |
| `tools/build-web.sh` | bundles `web/` with esbuild into the files the server embeds (run in the Docker build) |
| `tools/assets/` | generators of `assets/` (logos from `sites.json`, install page background); Python, run by `make assets` |
| `assets/` | generated, committed; `make check-assets` (part of `make ci`) fails when it is stale |
| `screenshots/` | `downloaded.png`: the old page, source of the install page background; `install.jpg`: the README's |

The UI is in Hungarian; everything else (code, comments, docs, commit messages) is in English.

## Architecture rules

### tiaWeb is the base, every site derives from it

- tiaWeb holds everything common: opening the window, the message protocol, flow control, chunked transfer, finding
  `<video>` elements, the item list and selection, file naming, saving.
- A site (tiaTube, tiaFace, tiaVidea) is a subclass of tiaWeb and overrides only what is specific to it. Something a
  site needs goes into tiaWeb when another site could use it, otherwise it stays in the site's class.
- The window follows the same split: a common UI and a small per-site part.
- A site's name, color, logo word and hosts live in `sites.json` only; everything else reads them from there.
- The window's code has no site names in its logic: what differs per site is in `web/page/parts.js`.

### No duplication, in any language

- A rule lives in one place. File names are made in the window (`web/page/names.js`; the server only refuses an unsafe
  name); the message protocol's names and limits are in `web/shared/protocol.js`.
- The server sends status codes, never UI text: the window owns every Hungarian string.

### Bookmarklet versions

- An installed bookmarklet stays as the user dragged it; the window comes fresh from the server. The bookmarklet
  passes its number (`BOOKMARKLET`) and `PROTOCOL` (`web/shared/protocol.js`) to the window: an older number gets a
  note to update, another protocol is refused.
- The user sees one version, short for the UI: `v<YY>.<N>`, the year and the count of the year's bookmarklets from 0
  (after v26.6 the first release of 2027 is v27.0, its next bookmarklet v27.1). The tag is `v<YY>.<N>.<patch>`, the
  install page shows `v<YY>.<N>`, and a new bookmarklet is named after the release it comes with
  (`web/shared/bookmarklets.js`). The install page names the button `tiaTube <name>`, the browser names the bookmark
  after it, so the bookmarks bar tells the old one from the new one. Numbers 1-5 (3.x releases) keep their numbers as
  names (`v5`): the users' bookmarks are titled so.
- A changed bookmarklet raises N (`27.1.0`); a release that changes no client code, so the user updates nothing,
  raises only the patch (`27.0.1`). The latest bookmarklet's name is thus the install page's version. Raise
  `BOOKMARKLET` (it only grows, also over a new year), add its name for the coming release to
  `web/shared/bookmarklets.js`, then add its `<number> <build>` line to `web/bookmarklet/builds.txt`;
  `make check-bookmarklet` (part of `make ci`) fails until then.
- A check of a failure belongs in the window, which every bookmarklet gets fresh; the bookmarklet only checks what the
  window cannot see (a failure before the window opens, a window it cannot answer).
- Raise `PROTOCOL` when an installed bookmarklet can no longer work with the window or the server (a changed message,
  a security fix). A change that keeps the old bookmarklet working leaves it alone.
- A value the server and the client must agree on (e.g. a size limit) comes from the server's API response; the
  client does not hardcode it.

### Transcoding

- A transcode option is never the default: the window marks it as slow and recommends the option without one.
- The server runs one transcode at a time and a few remuxes in parallel; a waiting job shows its queue position.

## Running

- The `Makefile` is the one interface, locally and in CI (`.github/workflows/ci.yml` runs `make ci`). Everything
  builds and runs in Docker; nothing is installed on the developer's machine. All are safe to run:

  | target | what |
  |---|---|
  | `make test` | gofmt, go vet, Go tests with ffmpeg (race detector on) |
  | `make image` | the runtime image `tiatube:dev` |
  | `make run` / `make run-test` | the image on `http://127.0.0.1:8765/`, read-only, non-root; `run-test` turns on test mode |
  | `make stop` | stops it |
  | `make web` | the bundled web files into `dist/web`, to look at them |

- Test mode (`TIATUBE_TEST=1`) adds `/api/debug-zip` (keeps a ZIP the window built) and `/api/test/loader`. A browser
  test runs the bookmarklet with the loader: on the video page, with CSP bypassed (CDP `Page.setBypassCSP` and a
  reload; YouTube's Trusted Types block `eval`), add a `message` listener that evaluates `e.data.ttTestCode`, then
  `window.open('<origin>/api/test/loader', 'tiatube')` with a user gesture. The loader sends the bookmarklet code, and
  the bookmarklet reuses that window; the loader also sets test mode for it (`sessionStorage` `tt-test`), so a file
  built in the window goes to `/api/debug-zip` instead of a save dialog. Close that window before the next test:
  Chrome allows only the first automatic download of a window. A plain `fetch` of the code from the video page waits on Chrome's local network
  access permission.
- Testing a capture needs a real desktop Chrome, logged in where the site needs it; no headless browser.
- After a fix and before a release, run the `smoke-test` skill item by item: a fix often breaks a flow it does not
  touch.

## Public repository

This repository is public. No private data in any file, commit message, test fixture or screenshot: no host names of
a deployment, no personal accounts, no captured media or page data of real people, no cookies or tokens. The
deployment (host, domain, TLS, reverse proxy) lives outside this repository. Review the whole outgoing range before a
push.

## Commit conventions

See the `commit-messages` skill: `<area>: Subject`, brief bullet-list bodies, referencing the patch a fix regresses.
No `Co-Authored-By` or similar trailers. Commits and tags are signed (`commit.gpgsign`, `tag.gpgSign`).

`devel` is the working branch; `master` holds the releases. A release is an annotated tag `v<YY>.<N>.<patch>` (see
Bookmarklet versions) with a bullet changelog in its message and a GitHub release taken from it, only when the owner
asks.

## Docs

A README states what is, this file and the skills state what to do. Plans (what will or might happen, with the
reasoning) live in `.claude/plans/YYYY-MM-DD-title.md` and stay after they are applied.

Knowledge about working in this repo (a correction, a "remember" / "emlékezz", a rule for runs, commits or docs) goes
into this file or the repo's `.claude/skills/` in the same turn, never into Claude's private memory: memory is not
versioned, and other sessions and agents do not see it.
