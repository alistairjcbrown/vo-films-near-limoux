# vo-films-near-limoux

Scrapes [Cinefil](https://www.cinefil.com/seances-cinema/limoux-11) for
_version originale_ film showings near Limoux and publishes them as a static
site via GitHub Pages. Built nightly by [`.github/workflows/build-site.yml`](.github/workflows/build-site.yml).

## Scraping & Cloudflare

The Cinefil pages are behind a Cloudflare managed challenge (Turnstile). The
scrape uses [Camoucat](https://camoubrowser.com/) (formerly Camoufox; a
hardened, anti-fingerprint Firefox build), which clears the challenge where
Chromium-based automation could not. `get-data.js` detects the challenge and waits for it to
clear, and fails loudly (rather than publishing a blank page) if it can't or if
no showings are found.

Cloudflare also flags GitHub-hosted (datacenter) IPs, so the **build job runs on
a self-hosted runner** on a residential IP. Deployment stays on a GitHub-hosted
runner so the Pages credentials never touch the self-hosted machine.

Because the pages can't easily be fetched from anywhere else, every page the
scrape loads is saved to `./page-snapshots/` (as it was left, even if the scrape
failed on it). CI uploads these as the `page-snapshots` artifact of each run,
kept for 14 days, to debug markup changes and test parser fixes against.

## Tests

Parsing lives in [`parse.js`](parse.js), separate from the browser fetching in
`get-data.js`, and is tested offline against real saved pages in
[`test/fixtures`](test/fixtures):

```bash
npm test
```

When Cinefil's markup changes, download the `page-snapshots` artifact from a
run, refresh the fixtures from it (this strips scripts, menus, ads etc. to keep
them small), then fix the parser until the tests pass, updating any expected
values that legitimately changed:

```bash
node scripts/update-fixtures.js ~/Downloads/page-snapshots/{seances-cinema_limoux-11,cinema_elysee-limoux_programmation,cinema_colisee-carcassonne_programmation,cinema_le-familia-quillan_programmation}.html
```

## Local development

```bash
npm ci
mkdir -p ~/Library/Caches/camoucat   # macOS; ~/.cache/camoucat on Linux (see below)
npx camoucat fetch      # one-time: downloads the Camoucat browser
npm run build           # writes ./site/index.html (opens a visible browser)
```

## Self-hosted runner setup

The build job targets a runner labelled `self-hosted` + `vo-films-runner`. The
workflow intentionally does **not** install system packages at runtime (so the
nightly run never mutates the host with `sudo`), so pre-install these once when
provisioning the runner (Debian/Ubuntu):

```bash
# Firefox system libraries (Camoucat is Firefox-based) + Xvfb for the
# headless: "virtual" display the scrape uses in CI.
npx playwright@latest install-deps firefox
sudo apt-get install -y xvfb
```

### Installing the Camoucat browser

Each `camoucat` npm release is paired with one tested browser build, and
`camoucat fetch` installs exactly that build. The npm version is pinned in
`package.json`, so the browser only changes when we bump the package.

Install it once on the runner, from a checkout of this repo:

```bash
npm ci
mkdir -p ~/.cache/camoucat
npx camoucat fetch
npx camoucat version   # should show "Installed  Yes"
```

Create the folder first: without it, Camoucat reuses an existing
`~/.cache/camoufox` folder and deletes the old Camoufox browser in it.

The workflow checks the browser is installed before scraping, so after bumping
`camoucat`, run `npx camoucat fetch` on the runner again.

Hardening notes (the repo is public):

- **Register the runner at the repository level** and label it `vo-films-runner`.
  Org-level runners from another organisation cannot be shared to this
  personal-account repo.
- This workflow only triggers on `schedule` / `workflow_dispatch` (never
  `pull_request`), so fork PRs cannot execute code on the runner. Keep it that
  way — protect `main` so trigger changes are reviewed, and enable "Require
  approval for all external contributors" under Settings → Actions.
