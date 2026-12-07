# Fourier Labs – Vercel release package

Fourier Labs v3: an interactive digital signal processing laboratory (Fourier transform, frequency-domain
analysis, audio filtering and signal reconstruction). This folder is the complete web application and is itself
the Vercel project root. It is a static site: every computation, including the processing of audio files a
visitor opens, runs in the visitor's browser. There is no backend, no database and no environment variable.

**Deployment status: not deployed yet.** The package has been built and tested locally (see *Verification* below);
no Vercel deployment has been made from it.

## Contents

```
.
├── README.md              this file
├── package.json           scripts, dependencies, engines (Node 22.x)
├── package-lock.json      exact dependency versions (used by npm ci)
├── vercel.json            Vercel settings and HTTP headers (CSP, security, caching)
├── .vercelignore          files the Vercel CLI does not upload (node_modules, dist, test output, .env, a personal recording)
├── .gitignore             the same for git
├── index.html             entry page
├── vite.config.ts         build (relative paths), offline build mode, audio manifest, preview headers, test config
├── tsconfig.json, eslint.config.js, playwright.config.ts
├── src/                   TypeScript DSP engine (dsp, signal, audio, sim, viz, lib), React UI, Web Worker
├── public/                demo clip (CC0), self-hosted MathJax, favicon, third-party licences (vendor/LICENSES.md)
├── scripts/               offline single-file build and its smoke test; reference-data tools
└── tests/                 unit tests (Vitest), browser tests (Playwright), reference fixtures
```

## A. Requirements

* Node.js 22 and npm (`package.json` pins `22.x`; other versions print an `EBADENGINE` warning and are untested).
* A Vercel account.
* An internet connection for `npm ci` and for deploying.
* Optional, for browser tests: Playwright's Chromium (`npx playwright install chromium`).

## B. Local verification (optional, recommended)

Extract the ZIP into a new folder, open a terminal in that folder, then:

```bash
npm ci              # installs the exact versions from package-lock.json
npm run build       # type check + production build into dist/
npm run preview     # serves dist/ at http://localhost:4173 with the production headers (Ctrl+C to stop)
```

Further checks:

| Command | Checks |
|---|---|
| `npm run typecheck` | TypeScript, strict |
| `npm run lint` | ESLint, zero warnings |
| `npm test` | unit and numerical tests |
| `npm run test:coverage` | the same with engine coverage thresholds |
| `npx playwright install chromium` then `npm run test:e2e` | browser tests against the production build (about 10 minutes) |
| `npm run build:single && npm run test:single` | offline single-file build `dist-single/index.html` and its smoke test |
| `npm run verify` | all of the above in sequence |

In this standalone package 8 unit tests are reported as **skipped**: the 7 bit-for-bit comparisons with the
earlier v2 implementation and the check of the repository-root `vercel.json` need files that exist only in the
full project repository. `npm run sync:data` also needs the full repository.

## C. Deploy with the Vercel CLI

From the extracted folder (the one that contains `package.json` and `vercel.json`):

```bash
npx vercel login        # once: sign in (opens the browser or sends an e-mail link)
npx vercel              # first run links the folder to a Vercel project and creates a preview deployment
npx vercel --prod       # production deployment
```

`npm install` / `npm ci` is **not** needed before deploying: the CLI uploads the source and Vercel runs `npm ci`
and `npm run build` on its build servers. (Use `npm ci` rather than `npm install` for local checks, so that the
lockfile is not rewritten.)

The first `npx vercel` is interactive. Typical questions and answers:

| Question | Answer |
|---|---|
| Set up and deploy this folder? | **yes** |
| Which scope? | your account or team |
| Link to existing project? | **no** (first time) |
| Project name? | e.g. `fourier-labs` |
| In which directory is your code located? | **`./`** (this folder is the project root) |
| Want to modify the detected settings? | **no**: `vercel.json` sets them |

The CLI then writes a `.vercel/` folder (the link to your project; it is ignored by git and not uploaded), builds,
and prints the preview URL. `npx vercel --prod` deploys the same folder to the production URL. The exact wording of
the prompts depends on the CLI version. Non-interactive alternative after `npx vercel login`:
`npx vercel --yes` (uses the default answer to every prompt), then `npx vercel --prod`.

### Alternative: import from GitHub

```bash
git init && git add . && git commit -m "Fourier Labs v3"
git branch -M main
git remote add origin https://github.com/<user>/<repository>.git
git push -u origin main
```

In Vercel: **Add New → Project → Import** the repository. Leave **Root Directory** at the repository root (`./`),
because this folder is the project root. Do not change the build settings; press **Deploy**. Later pushes to `main`
deploy automatically.

## D. Deployment configuration (from `vercel.json` and `package.json`)

| Setting | Value |
|---|---|
| Framework preset | Vite (`"framework": "vite"`) |
| Install command | `npm ci` |
| Build command | `npm run build` (= `tsc --noEmit` type check, then `vite build`) |
| Output directory | `dist` |
| Node.js | 22.x (`"engines": { "node": "22.x" }`); this pin takes precedence over the Node.js version in Vercel's Project Settings |
| Environment variables | none |
| Rewrites | none: navigation uses the URL hash (`/#audio`), so refreshing any page loads `index.html` directly |
| Asset paths | relative (`base: './'`); the site also works under a sub-path or opened from `dist-single/index.html` |
| Headers | `Content-Security-Policy` (scripts only from the site itself; `worker-src 'self' blob:` for the inlined transform worker; `media-src 'self' blob:` for audio), `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`, `Cross-Origin-Opener-Policy`, `Permissions-Policy`; long-term caching for `/assets/*` and `/vendor/*`, one day for `/audio/*` |

The build output contains `index.html`, `assets/` (hashed bundles, Plotly loaded on demand, the Web Worker inlined),
`vendor/mathjax/tex-svg-full.js`, `audio/demo_clip_synth.wav`, `audio/manifest.json` and `favicon.svg`. Nothing is
loaded from another domain.

After deploying, check the live site (needs Chromium, see B):

```bash
BASE_URL=https://<project>.vercel.app npx playwright test tests/e2e/release.spec.ts
```

It loads every page and asset, checks the headers and the demo clip, runs the presentation guide (steps A–L) and a
phone session. Then, by hand: play the demo clip with sound, open an audio file of your own and confirm in the
browser's network panel that it is not uploaded.

## E. Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `npm ci` fails: lockfile out of sync | `package.json` or `package-lock.json` edited | restore both files from the ZIP; do not run `npm install` before `npm ci` |
| `npm ci` warns `EBADENGINE`, or the build fails with a syntax error | a Node.js version other than 22 | install Node 22 (`node -v`); on Vercel the `engines` pin selects 22.x |
| Build stops in `tsc` | a source file was changed | run `npm run build` locally to see the error |
| Vercel shows 404 or deploys nothing | the deployed folder is not the one containing `package.json` (for example its parent, or a nested copy) | deploy from the folder with `package.json` and `vercel.json`; in the dashboard, Root Directory must be `./` |
| Vercel ignores the settings | Build settings overridden in the dashboard | clear the overrides; `vercel.json` already sets them |
| Blank page; console mentions Content Security Policy | a proxy or another layer adds a stricter policy | keep the headers of `vercel.json` unchanged |
| Equations are missing | `vendor/mathjax/` not deployed | check that `dist/vendor/mathjax/tex-svg-full.js` exists after `npm run build` |
| Audio does not play on a phone | silent switch, or no user gesture | use the page's play buttons; check the media volume |
| An audio file is refused | the page names the reason (empty, over 400 MB, unsupported codec, too long) | WAV always works; MP3/OGG/FLAC/Opus decode in current browsers, M4A depends on the browser |
| Upload is slow or large | build output or `node_modules` uploaded | they are excluded by `.vercelignore`; keep that file |
| A personal recording should be published | `public/audio/project_recording.*` is excluded on purpose | remove that line from `.vercelignore` only if the recording's owner agrees |

Redeploy or roll back: Vercel dashboard → **Deployments** → menu of a deployment → **Redeploy**, or **Promote to
Production** for an earlier one. The site has no data to migrate.

## Features

Fourier transform and inverse transform for any length (radix-2 FFT and Bluestein's algorithm, input never
padded); frequency-domain analysis with windows, leakage and resolution; sampling and aliasing; audio import (WAV
parsed directly; MP3, OGG, FLAC, Opus, M4A via the browser at the file's own rate), playback, decomposition into
bands and strongest sinusoids; low-pass, high-pass, band-pass, band-stop and notch filtering; reconstruction with
the inverse FFT; STFT spectrogram; nine DSP learning modules with typeset equations; noise-removal simulation and
experiments; comparison with values generated by the project's MATLAB code (run in GNU Octave 8.4); presentation
mode (`/#audio?present=1`); WAV/CSV/Markdown export; light and dark themes; phone to desktop layouts; offline
single-file build.

## Known limitations

* Filtering removes only noise at other frequencies than the signal; it is zero-phase block processing of a stored
  segment (circular convolution), not a real-time filter.
* One decoded clip may hold at most 2²⁵ samples over all channels (about 6.3 min of stereo at 44.1 kHz); one
  analysed segment at most 2²¹ samples (30 s at 44.1/48 kHz, less at higher rates).
* Browser tests run in Chromium only; no screen-reader, Firefox or Safari testing has been done.
* Third-party licences: `public/vendor/LICENSES.md`.
