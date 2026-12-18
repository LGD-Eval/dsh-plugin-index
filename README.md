# LGD DSH plugin index (format 1) — draft

`index.json` is a DSH plugin market index (format 1). It currently lists **one** entry we can
honestly pin: `dsh-plugin-lgd-trust` 0.2.1 at git commit `bd3e54088e763b0af5298e04589ab5c2ccde8e48`
(the public repo `LGD-Eval/dsh-plugin-lgd-trust`, release v0.2.1).

## Validation done locally

- Parsed with DSH's own `@deepseek-ai/dsh-plugin-market-index` `parseMarketIndex`
  (from the running 0.3.0-rc.1 install) → **VALID, format 1, plugins=1**.
- `marketInstallTarget` gives
  `git+https://github.com/LGD-Eval/dsh-plugin-lgd-trust.git#bd3e54088e763b0af5298e04589ab5c2ccde8e48`.

## Not yet done

- **Not hosted.** Nothing is on https yet; Discover cannot read it until this directory is
  pushed to a static https host (GitHub Pages / object store).
- `dsh-plugin-uibc-verify` and `dsh-plugin-lgd-receipt` are intentionally omitted: their
  source repos/commits do not exist yet (no honest git URL to pin).
- We did not add an index source to the running profile (would be a profile change via
  Settings → Discover → Add index source).

## Hosting steps (once a repo exists)

1. Put `index.json` and `icons/` at static paths, e.g. GitHub Pages root.
2. URL: `https://<host>/dsh-plugin-index/index.json` (must be https, 2xx, no redirect).
3. DSH: Plugins → Discover → Add index source → that URL.
4. Confirm the card shows `dsh-plugin-lgd-trust 0.2.1` and installs from the git commit.

## Format notes

- `format: 1`; localized `title`/`description` objects use lowercase language keys with `en`.
- `versions[0].publishTimestamp` 1794185850 = release `v0.2.1` published 2026-11-09T00:57:30Z.
- The tagged package.json has no `engines.dsh`; DSH then checks peer dependencies or accepts
  the version. Do not invent an `engines` claim for it.
