# Development

Requires Node.js 22+ (the add-on runs Node 22: the Dockerfile's Alpine 3.22). `npm install` brings the one
runtime dependency (`qrcode`, for the QR code) and the dev tools (ESLint, TypeScript as a checker), which
aren't shipped.

```sh
npm install
npm run dev         # http://localhost:3000, restarts on changes
npm test            # unit, HTTP and add-on packaging tests (Node's built-in test runner)
npm run lint        # ESLint (eslint.config.js)
npm run typecheck   # type checks the JavaScript from its JSDoc comments (tsconfig.json); nothing is compiled
npm run check       # all three, as the pull request checks do
```

Open the dashboard with `#sounds` to hear every sound effect, or `#music` to listen to each tune.

| Variable     | Default           | Purpose                                                  |
|--------------|-------------------|----------------------------------------------------------|
| `PORT`       | `3000`            | Port to listen on                                        |
| `HOST`       | `0.0.0.0`         | Interface to bind                                        |
| `HOST_IP`    | auto-detected     | Address in the QR code, if detection picks the wrong one |
| `STATE_FILE` | `data/state.json` | Where games are saved                                    |
| `LOGO_FILE`  | built-in die logo | Your own logo image (png, jpg, webp, svg)                |
| `HTTPS_PORT`, `TLS_CERT`, `TLS_KEY` | off | Also serve https (PEM certificate and key, reloaded when renewed); the add-on uses 3443 with Home Assistant's certificate (`ssl` option) or one it makes in `run.sh` |
| `SECURE_HOST` | as `HOST_IP` | Host name in the secure address, when the certificate is for a domain |

The server doesn't know about Home Assistant: in the add-on, `run.sh` reads the add-on options
with bashio and sets these variables.

## Layout

This folder is a Home Assistant add-on (the files at the top) that contains the app (the rest).

```
config.yaml, Dockerfile, run.sh     Home Assistant add-on
README.md, DOCS.md, CHANGELOG.md    add-on store page, Documentation tab, changelog
eslint.config.js, tsconfig.json     lint and type-check settings (dev only)

src/                      server (Node, no framework)
  server.js               entry point: load config and state, start HTTP, graceful shutdown
  config.js               environment variables
  app.js                  HTTP routes: pages, static files, QR code, API
  game/state.js           state shape, migrations of older saved data, the view sent to screens
  game/actions.js         every game action, validated (the only code that changes state)
  game/activity.js        activity log: recording (merges quick taps), limits, cleaning saved logs
  store.js                JSON file storage: debounced, atomic writes
  sse.js                  Server-Sent Events hub for live updates
  static.js, network.js   safe static file serving, LAN address detection
  tls.js                  https certificate: reading it, and reloading it when it's renewed

public/                   browser (plain ES modules, no build step)
  index.html              tablet / TV page: start page and dashboard views (markup only);
                          served at / and at /table
  phone.html              phone controls (markup only)
  css/                    base.css (theme, shared components), lobby.css, table.css, phone.css
  img/logo.svg            app logo and browser icon; icon-*.png home-screen icons
                          (icon-180.png: iPhone / iPad, icon-maskable-512.png: Android; both on a gold sunburst)
  img/avatars/*.svg       player avatars, one token each, drawn by art/avatars.mjs (run it after changing one;
                          the ids must match AVATARS in js/shared/rules.js, a test checks it)
  media/wake.*            tiny silent video that keeps the screen on over plain http
  audio/instruments/      recorded notes for the music (FluidR3_GM, CC BY 3.0, see CREDITS.md there): only the
                          notes the tunes use, a note every three semitones
  manifest.webmanifest    web app manifest (home screen opens full screen)
  js/shared/              rules.js (also used by the server; the Player and View types every screen gets),
                          activity (log dialog), api, avatars (the avatar pictures as HTML), dialog, dom,
                          dungeon-names (+ New dungeon's suggestions), format, games, icons (line icons),
                          report (levels over the game from the log, pure), report-chart (its chart, full or
                          compact), screen, sex-icons, storage, win + win-story (the win popup / card);
                          device-check.js (plain script: sends phones to /join, keeps tablets and TVs)
  js/app.js               tablet / TV entry: switches between the start page and dashboard views, owns the
                          sound effects and music (shared by both views)
  js/lobby/               start page (lobby.js)
  js/table/               dashboard: dashboard.js, board, sizing, dialogs, report (chart dialog),
                          announcer (situations, pure) + lines (texts) + ticker (UI), sounds (effects),
                          music (player) + tunes (the original tunes, as text notation), sound-settings (popup)
  js/phone/               phone controls (main.js) and the phone's simpler report (report.js)

test/                     node:test suites
```

## How it works

**Data flow.** Screens send actions (`POST /api/actions`, e.g. `{ "type": "changeLevel",
"playerId": "…", "delta": 1 }`). The server validates and applies the action, saves, and
broadcasts the new view to every screen over `GET /api/events` (Server-Sent Events).
Screens never change state locally; they only render the latest view.

**Activity log:** every action records an entry in its game's `log` (see `src/game/activity.js`).
Screens send `source: "dashboard"` or `"phone"` with their actions so the log can show where a change
came from. The log isn't part of the live view (it would grow every update); screens fetch it from
`GET /api/log?game=<id>` when it's opened.

**Actions:** `addPlayer`, `removePlayer`, `setAvatar`, `setSex`, `changeLevel`, `setLevel`, `changeGear`, `undoWin`, `die`,
`newGame`, `switchGame`, `deleteGame`. See `src/game/actions.js`.

**Saved data** is versioned (`schema`). `normalizeState` upgrades older files on load, so
updates never lose games.

**Updates while a page is open:** every view carries the app version; a page that sees a new
version reloads itself.

**One page for tablets and TVs:** browsers leave full screen whenever a new page loads, so the start page
and the dashboard are two views of `index.html`. `js/app.js` switches between them with
`history.pushState` (the address still changes to `/table` and back, and the back button works). The
dashboard's announcer, sounds and level watching only run while its view is shown.

**Music:** `js/table/music.js` plays the tunes in `js/table/tunes.js` with the Web Audio API: each note is the
nearest recorded note in `public/audio/instruments/`, played slightly faster or slower, scheduled a little ahead.
The start page plays one tune; a game shuffles them all: every tune plays once before any comes back, the start
page's included once it has played there (the order is kept per screen in localStorage). The recordings start
loading with the page, one instrument after another, the guitar first; a TV waits for the guitar before the first
tune. Each tune's `style` picks its arrangement (a band, a piano solo, a cello over a guitar…), and chords may be
sevenths (`G7`, `Cmaj7`, `Am7`). If you add a tune that goes lower or higher than the others, check its notes
still have a recording near them.

**Winning:** a player at level 10 ends the game. Changes to its players are refused (409) until `undoWin` puts the
winner back to their level before; starting, switching and deleting games still work. A game with a winner is
listed under past games with a recap instead of resume.

**Home-screen icons over https:** the tablet doesn't trust the add-on's own certificate, and "Add to Home
Screen" then may not download the icons (it shows a plain letter). So over https, `src/app.js` puts
`img/icon-180.png` and `img/icon-192.png` into the page as `data:` URLs; over http the pages are sent as they are.

**Paths are relative** (`api/actions`, `css/…`), so the app also works in the Home Assistant
sidebar, which serves it under `/api/hassio_ingress/<token>/`.

## Releasing a new version

1. Bump `version` in **both** `config.yaml` and `package.json` (a test fails if they differ).
2. Add an entry at the top of `CHANGELOG.md`.
3. Run `npm run check`, then open a pull request into `main`: it checks the version went up and runs lint, types
   and tests (`.github/workflows/pull-request.yml`). Merging releases it: Home Assistant shows the update in the
   add-on store.

Games are kept in the add-on's `/data` folder across updates.

## Store images

`icon.png` (128×128) and `logo.png` (250×100) are what Home Assistant shows in the add-on store.
They are rendered from `public/img/logo.svg` and `art/store-logo.svg`; after changing either, run:

```sh
docker run --rm -v "$PWD:/addon" -w /addon alpine:3.20 sh art/render.sh
```

**Keeping the screen on:** `js/shared/screen.js` uses the Wake Lock API where the browser allows it
(https or localhost). On plain http, which is how tablets reach the add-on at home, it loops the tiny
silent video in `public/media/` instead (regenerate it with `art/wake-video.sh`). Safari only plays
video from servers that support byte ranges, which `src/static.js` does.

Android Chrome no longer keeps the screen on for that video, so the add-on also serves https on port
3443 with a self-made certificate: `run.sh` creates it in `/data/tls/`, and again if the address changes.
It's a plain server certificate (`CA:FALSE`), so even if someone installed it on a device it couldn't vouch
for other websites. It's deliberately not offered for download; tablets accept the browser warning once.

## Testing the add-on image locally

```sh
docker build --build-arg BUILD_ARCH=amd64 -t munchkin-counter .    # BUILD_FROM defaults to the Home Assistant base image
docker run --rm -p 3000:3000 -v munchkin-data:/data \
  --add-host supervisor:127.0.0.1 -e HOST_IP=192.0.2.10 munchkin-counter
```

`run.sh` reads the add-on options from the Home Assistant Supervisor. Outside Home Assistant there
is none, so `--add-host` makes that lookup fail fast (it logs two harmless errors), and `HOST_IP`
is passed directly instead.
