# ofek planner

A Home Assistant app (formerly called an add-on). It runs a household's wealth and planning
engine as a small HTTP service, so a private finance assistant can ask it what the household
holds today and how old each figure is.

**The image is private.** This repository holds only the app's manifest, this page and its icon:
no source code and no data. Home Assistant can install the app only with a registry credential
that is allowed to read the image. Without one, the install fails with "unauthorized" or "denied".

## Install

1. **A registry credential.** On GitHub, create a personal access token (classic) with only the
   `read:packages` scope. GitHub Packages does not accept fine-grained tokens.
2. In Home Assistant, go to **Settings → Apps → App store**, open the **⋮** menu (top right),
   choose **Registries**, and add: registry `ghcr.io`, your GitHub user name, and the token as
   the password.
3. In the same **⋮** menu, choose **Repositories** and add:
   ```
   https://github.com/shaiu/ha-apps
   ```
4. Install **ofek planner** from the store, fill in the options (below), and start it.

## Options

| Option | What to put there |
|---|---|
| Planner token | A long random string, at least 32 characters (for example the output of `openssl rand -hex 32`). Every request except health sends it as `Authorization: Bearer <token>`. |
| Access team domain | Your Cloudflare Access team domain, `<team>.cloudflareaccess.com`. Set it together with the audience tag, or leave both empty. |
| Access audience tag | The **Application Audience (AUD) Tag** of the Access application in front of this app. With both Access options set, every request except health also needs a valid Access token for that application, so the LAN port is closed even to someone who has the planner token. |
| Curator URL | Optional. The curator app's API as seen from Home Assistant, for example `http://172.30.32.1:8507`. |
| Curator token | The curator's API token. Set it with the curator URL, or leave both empty. |
| IBKR Flex token | Optional. A read-only Flex Web Service token. Set it with the query id, or leave both empty. |
| IBKR Flex query id | The Flex query's id (digits only). |

A setting that is missing or half set never stops the app. `GET /v1/health` says which setting is
wrong (by name, never its value), and every other route answers `503 auth_not_configured` until
the auth settings are fixed. A feed with half its options does not run, and the log says which
option is missing.

## Data folder

The planner keeps its files in this app's config folder: `/config` inside the app, and the
folder ending in `_ofek_planner` under `addon_configs` on the host (reachable with the Samba app).
It is part of the app's backup.

| File | Who writes it |
|---|---|
| `config.json` | The planner, through `PUT /v1/config` (preview first). |
| `schedules/<id>.json` | You, by hand: the mortgage schedules the config names. |
| `holdings.json` | You, by hand: which balances the household tracks. |
| `feeds.json` | You, by hand: which holding each nightly feed fills. |
| `observations.jsonl`, `config-writes.jsonl`, `history/` | The planner. Append-only; do not edit. |

The planner reads every file on every request. A file that fails its checks is refused with
`500 data_damaged`, naming the file and the line, and is never half-read.

## Screens in the sidebar

The app also serves its screens (Overview, Annual table, Scenarios, Assumptions, Config JSON and
the setup wizard) inside Home Assistant. Turn on **Show in sidebar** on the app's **Info** page, or
use **Open web UI**. Home Assistant signs you in, so the screens need no planner token, and they
work wherever you can open Home Assistant.

The screens read and write the same `config.json` the API does. Edits stay in a draft in your
browser until you choose **Save to Home Assistant**: the list of changes is shown first, and only
**Confirm save** writes. If the config changed on the app since the page loaded, the save is
refused and nothing is written; reload to see the newer config. The config each save replaced is
kept in `history/`.

The screens answer only through Home Assistant: their port is not mapped to the host.
A draft is kept in that browser until it is saved or discarded. On a shared screen, such as a wall
tablet, discard a draft you do not save.

## HTTP API

Host port 8508 by default (port 5008 inside the app), all routes under `/v1`. `GET /v1/health`
needs no token and says only whether the planner is ready. If port 8508 is taken, Home Assistant
says "port … is already in use" when the app starts: set another free port under **Network** and
start it again.

## Updates

A new version shows an **Update** button in Home Assistant. The registry credential must still be
valid to download it. An expired token does not stop the running app; only the update fails.

## Known limitations

- Experimental: 0.x versions may change options and files. Read the release notes before
  updating.
- One household per app.
