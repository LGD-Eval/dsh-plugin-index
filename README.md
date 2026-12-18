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
- **Not yet installed from Discover**: no index source was added to the running
  profile (that is a Profile/Settings write via the Discover UI).

## Not listed yet (honest)

`dsh-plugin-uibc-verify` and `dsh-plugin-lgd-receipt` are installed and in use locally,
but they have no public source repository/commit yet — no honest git URL to pin, so
they are not in this index. Add them after their source repos exist.

## Files

- `index.json` — format 1 (localized title/description as objects with `en`/`zh`)
- `icons/dsh-plugin-lgd-trust.svg` — from the pinned tag's `icon.svg` (349 bytes)
