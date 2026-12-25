# Localization Project Audit & Public Release Checklist

[简体中文](收尾审计与发布清单.md) | **English**

Audit date: 2026-10-19

## Project & Git Context

- Initial local directory had no Git repository, remote, or history; a fresh public repository was initialized at `metalmouse2022-dev/sakura-wars-gb2-chinese-localization` (`main`).

## Directory Audit Summary

| Path | Files | Approx. Size | Decision |
|---|---:|---:|---|
| `translations/` | 346 | 13.47 MB | Core translation drafts & tables — keep |
| `fonts/` | 18 | 39.28 MB | Keep Ark-Pixel (OFL 1.1) + license; exclude `xiaodianzhen` font binary (unclear origin) |
| `outputs/` | 11 | ~8.4 MB | ROMs/saves/screenshots — excluded from public repo |
| `work/` | 181 | 1.35 MB | Experimental scripts/states — excluded |
| `bgb/` | 7 | 1.26 MB | Emulator & personal recent-ROM path config — excluded |
| `_archive/` | 3 | 0.21 MB | Backups — excluded |
| `scratch/` | 8 | 0.03 MB | Temporary scripts — excluded |
| `docs/` | 3 | ~0.07 MB | Postmortem, Localization Guide, and this checklist — keep |
| `__pycache__/`, `.work64/` | — | — | Regenerable caches removed locally |

## Documentation, Secrets & Licensing

- Absolute local paths in `docs/sakura_taisen_gb2_localization_postmortem.md` (Chinese) were converted to repo-relative links.
- Earlier records (`translations/汉化翻译报告.md`, `translations/主线剧情编码规范.md`) retain historical discrepancies against the final postmortem; unify after a clean rebuild.
- No API keys or private keys found. `bgb/bgb.ini` contained a personal disk path and is excluded.
- `.gbc` ROMs, `.sav`, `.ram`, and `.sn*` snapshots are excluded via `.gitignore`.
- Ark-Pixel comes from [TakWolf/ark-pixel-font](https://github.com/TakWolf/ark-pixel-font) (SIL OFL 1.1); only the Simplified Chinese variant and license text are included.
- `xiaodianzhen` comes from [pixel-font-legacy/xiaodianzhen-pixel-font](https://github.com/pixel-font-legacy/xiaodianzhen-pixel-font); because the original font's authorship and copyright are unknown, its font file is excluded and only its disclaimer README is kept.
- Windows SimSun is an OS font and is never redistributed.

## Excluded Intermediate Files & Limits

- Excluded unused intermediate files: `translations/story_truncated_fixed.txt`, `translations/story_truncated_fixed2.txt`, and `translations/menu_banner_perfect.bin`.
- Because the original ROM is absent from the workspace, full clean rebuild and emulator regression were not re-run during publishing.
- No umbrella license is declared for the repository as a whole.
