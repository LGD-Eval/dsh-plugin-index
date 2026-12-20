# LGD DSH plugin index (format 1)

**Live index URL:** https://lgd-eval.github.io/dsh-plugin-index/index.json
Icons: https://lgd-eval.github.io/dsh-plugin-index/icons/

Add it in DSH: **Plugins → Discover → Add index source →** paste the index URL.

Currently lists **2** entries:

- `dsh-plugin-lgd-trust` 0.2.1 — pinned to `bd3e54088e763b0af5298e04589ab5c2ccde8e48` in `LGD-Eval/dsh-plugin-lgd-trust` (release v0.2.1, 2026-11-09T00:57:30Z).
- `@synomosai/lgd-lab-dsh` 0.1.0 — pinned to `09ef95f177875da3c26a95d134f3d44854b144ca` in `SynomosAI/lgd-lab`, package directory `dsh-plugin` (release v0.1.0, 2026-12-20T04:40:29Z; `publishTimestamp` 1797741629).
  - market install target: `git+https://github.com/SynomosAI/lgd-lab.git#09ef95f177875da3c26a95d134f3d44854b144ca&path:/dsh-plugin`
  - homepage: https://synomosai.github.io/lgd-lab/
  - prototype; not a certification. It needs `uvx` and network on first use because the MCP server is fetched from the LGD Lab main repo.
  - neither package declares `engines.dsh`; do not invent an `engines` claim.

## Validation

- Both entries are format 1: localized `title`/`description` are objects with `en`/`zh`.
- The LGD Lab source is a git commit pin plus a package subdirectory (`path`), which DSH's market index supports.
- Live hosted index: https://lgd-eval.github.io/dsh-plugin-index/index.json
- The second entry was merged in [PR #1](https://github.com/LGD-Eval/dsh-plugin-index/pull/1) on 2026-12-20 and is live at the index URL. A running Desktop `plugin_market` reader may still show its earlier one-entry listing until its cache refreshes; reload DSH before reporting it as visible in the UI.

## Not listed yet (honest)

`dsh-plugin-uibc-verify` and `dsh-plugin-lgd-receipt` are installed and in use locally,
but they have no public source repository/commit yet — no honest git URL to pin, so
they are not in this index. Add them after their source repos exist.

## Files

- `index.json` — format 1 (localized title/description as objects with `en`/`zh`)
- `icons/dsh-plugin-lgd-trust.svg` — from the pinned tag's `icon.svg`
- `icons/dsh-plugin-lgd-lab.svg` — copied from the pinned LGD Lab commit's `dsh-plugin/icon.svg`
