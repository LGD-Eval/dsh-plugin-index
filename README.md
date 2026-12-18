# LGD DSH plugin index (format 1)

**Live index URL:** https://lgd-eval.github.io/dsh-plugin-index/index.json
Icons: https://lgd-eval.github.io/dsh-plugin-index/icons/

Add it in DSH: **Plugins → Discover → Add index source →** paste the index URL.

Currently lists **1** entry: `dsh-plugin-lgd-trust` 0.2.1.

- git source pinned to commit `bd3e54088e763b0af5298e04589ab5c2ccde8e48`
  (public repo `LGD-Eval/dsh-plugin-lgd-trust`, release v0.2.1, 2026-11-09T00:57:30Z)
- `marketInstallTarget`: `git+https://github.com/LGD-Eval/dsh-plugin-lgd-trust.git#bd3e54088e763b0af5298e04589ab5c2ccde8e48`
- index `publishTimestamp` 1794185850 = the release time above
- the tagged package.json has no `engines.dsh`; DSH then falls back to its peer
  dependencies (none) — do not invent an `engines` claim.

## Validation

- Parsed locally with DSH's own `@deepseek-ai/dsh-plugin-market-index` `parseMarketIndex`
  (from the running 0.3.0-rc.1 install) → **VALID, format 1, plugins=1**.
- Hosted over HTTPS via GitHub Pages; `index.json` and the relative icon
  both returned 200 with no redirect.
- Index source added to the running desktop profile's plugin-market config.
- **Installed from this index in the current profile** (2026-12-18):
  `plugin_market list_plugins` → `installation.status = installed`,
  `installedVersion = 0.2.1`; `install_bundle(marketInstallTarget)` →
  `application: applied`, `warnings: []`. The old `@local/lgd-trust` local link was
  removed; `dsh-plugin-lgd-trust` is now a git-pinned dependency
  (`git+https://github.com/LGD-Eval/dsh-plugin-lgd-trust.git#bd3e540…`).
- Local GitHub connectivity measured ~6.5 s, above plugin-manager's default 5 s check;
  the local profile sets `githubConnectionTimeoutMs` / `gitTransportTimeoutMs` = 60000.
- This is a CLI/plugin_manager-driven install from the index target, not a click in
  the Discover UI (the UI page itself was not screenshotted).

## Not listed yet (honest)

`dsh-plugin-uibc-verify` and `dsh-plugin-lgd-receipt` are installed and in use locally,
but they have no public source repository/commit yet — no honest git URL to pin, so
they are not in this index. Add them after their source repos exist.

## Files

- `index.json` — format 1 (localized title/description as objects with `en`/`zh`)
- `icons/dsh-plugin-lgd-trust.svg` — from the pinned tag's `icon.svg` (349 bytes)
