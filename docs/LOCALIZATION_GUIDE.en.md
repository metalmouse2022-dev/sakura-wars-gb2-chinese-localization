# Sakura Wars GB2 (GBC) Simplified Chinese Localization Guide

[简体中文](README_汉化者指南.md) | **English**

> Summarized from project scripts and [`sakura_taisen_gb2_localization_postmortem.md`](sakura_taisen_gb2_localization_postmortem.md) (Chinese). Addresses, coverage counts, and ROM checksums reflect historical project notes and should be re-verified after rebuilding locally.

## Project Overview

A Simplified Chinese ROM patch pipeline for *Sakura Taisen GB2: Thunderbolt Sakusen* (Game Boy Color). Story dialogue and non-story 8×8 text use separate font/injection pipelines: `inject_fixed2.py` handles main story chapters while `inject_dungeon.py` handles dungeon, battle, exploration, and system text. `build_all.py` invokes both in order.

Key directories:
- `translations/story/`: Chapters 1–14 main story scripts.
- `translations/dungeon/`: Dungeon/sortie text and per-bank drafts.
- `translations/battle/`, `translations/exploration/`, `translations/system/`: Battle, exploration, and system text.
- `fonts/`: Ark-Pixel from [TakWolf/ark-pixel-font](https://github.com/TakWolf/ark-pixel-font) (SIL OFL 1.1, license included); `xiaodianzhen` from [pixel-font-legacy/xiaodianzhen-pixel-font](https://github.com/pixel-font-legacy/xiaodianzhen-pixel-font) (**excluded** because original font authorship/copyright is unknown—see [`fonts/xiaodianzhen/README.en.md`](../fonts/xiaodianzhen/README.en.md)).
- `outputs/`: Local build outputs (ROMs, saves, and emulator states are excluded from Git).
- `docs/`: Guides, postmortem, and audit checklist.

Earlier records [`translations/主线剧情编码规范.md`](../translations/主线剧情编码规范.md) (Chinese) and [`translations/汉化翻译报告.md`](../translations/汉化翻译报告.md) (Chinese) reflect older stages (2026-10-17); treat `inject_fixed2.py` and `inject_dungeon.py` as the source of truth.

## Environment and Reproduction

### Dependencies
- Python 3
- `Pillow` (`PIL`) and `zhconv`
- Windows system font `C:/Windows/Fonts/simsun.ttc` (referenced by story injector; do not redistribute)
- `fonts/xiaodianzhen/xiaodianzhen-8px.ttf` (user-supplied or replaced with a licensed font; see [upstream LICENSE-FONT.md](https://github.com/pixel-font-legacy/xiaodianzhen-pixel-font/blob/master/LICENSE-FONT.md))
- Optional: `PyBoy` for headless emulator QA scripts

### Required Input
- Legally obtained original Japanese ROM: `Sakura Taisen GB2 - Thunderbolt Sakusen (Japan)(Sega)(32Mb).gbc` (never commit ROMs to Git).

### Build Steps
1. Install Python, `Pillow`, and `zhconv`, and supply the required fonts.
2. Place the matching Japanese ROM at the expected path in the repository root.
3. Run `python build_all.py` (produces `outputs/Sakura Taisen GB2 - Chinese_Fixed.gbc`).
4. Verify build logs, output size, SHA-256, Header Checksum, and Global Checksum.
5. Run emulator spot checks and headless QA scripts against key story scenes and UI.

Historical final ROM record (not re-verified in this public checkout): size `4,194,304` bytes, SHA-256 `27EFB1F9F3793B43EB793AFE16F23E4680C464048AB550746ECB32DA0E0FA8A8`, Header Checksum `0xDA`, Global Checksum `0xD4FB`.

## Translation & Encoding Conventions

- Preserve entry counts, control codes, jump/choice IDs, line breaks, and slot byte limits; never overwrite control bytes after text slots.
- Protect native single-byte kana ranges (`H=0`) used by naming/menu screens from dynamic kanji allocation.
- Preserve consecutive blank lines where they control paging/layout.
- Build a blacklist of all Shift-JIS codes already used in translation drafts before redirecting dungeon kanji slots.
- ROM addresses, banks, and compressed stream sizes are version-specific—re-verify if targeting a different ROM revision.

## Key Historical Issues & Fixes

1. **Timed choices skipping dialogue**: Fixed by protecting choice IDs/fixed slots and writing strictly within computed text slot bounds.
2. **Garbled kana on the name-entry screen**: Dynamic kanji overwrote `H=0` native UI characters; fixed by reserving the native kana range.
3. **Missing glyphs / boxes**: Fixed via Ark-Pixel and system font fallback checks.
4. **Compressed graphics overflow**: Compare compressed size against available space before writeback, or relocate and update all callers/pointers.
5. **UI tile corruption after paging**: Update both visible rows and off-screen backup template tilemap rows, verifying VRAM bank and attributes.
6. **Redirected glyph pool collisions**: Exclude every Shift-JIS code used across the full script set before assigning redirect slots.

## Verification Checklist

- [ ] Deterministic rebuild from clean original ROM yields matching hash.
- [ ] Header Checksum, Global Checksum, size, and ROM revision verified.
- [ ] Story branches and timed choices verified across chapters.
- [ ] Name entry, kana/kanji paging, delete/confirm, save/load, and title menu verified.
- [ ] Dungeon, battle, exploration, status, strategy, and inventory UI checked for corruption/overflow.
- [ ] Secret/ROM/font/large-file scan completed prior to publishing.

## Known Limitations

- Story injector currently hardcodes the Windows SimSun path.
- Public checkout lacks the original ROM and excluded `xiaodianzhen` font file, so it cannot build out of the box.
- Some counts differ between older reports (`translations/汉化翻译报告.md`, `translations/主线剧情编码规范.md`) and the final postmortem; unify after the next clean rebuild.
