# Dual Title — *DARK SOULS II: Scholar of the First Sin*

NPC dialogue, cutscene narration and area names drawn in two languages: Simplified Chinese on top, English below.
Everything else follows the game language.

## Install

Requires [ModEngine2 for DS2 SotFS](https://www.nexusmods.com/darksouls2/mods/1817).

1. Copy `dinput8.dll` and `modengine.ini` from ModEngine2 into the game folder — the one that contains `DarkSoulsII.exe`.
2. Copy the `mods` folder from this archive into the same place.

## Uninstall

Delete `mods\`, `dinput8.dll` and `modengine.ini`. No game file is modified.

## What changes

| | Chinese (game language) | English (game language) |
|---|---|---|
| Dialogue + narration (27 FMGs) | Chinese over English | Chinese over English |
| Menus, items, prompts (43 FMGs) | Simplified Chinese | English (vanilla) |
| Area names (52 banners) | Chinese over English, 3072×192 | Chinese over English, 3072×192 |

`mods\font\` carries the Simplified Chinese atlas in **both** `Chinese` and `English` — the English slot needs CJK glyphs for the Chinese line of the dialogue. Latin text in English mode therefore renders with that atlas's Latin glyphs rather than the vanilla English typeface.

## Notes

- The game language can be Chinese or English; the two slots are prepared differently, as above.
- Five FMGs with no translatable text (`staffroll`, `pluralselect`, `shop`, `bloodmes/m10_02_00_00`, `talk/m50_36_00_00`) are passed through unchanged.
- Two English-only area names (`map_name_503760`, `map_name_503770`) stay vanilla; the source text pack has no Chinese counterpart.
- ModEngine blocks network access by default (`blockNetworkAccess=1` in `modengine.ini`). Turning it off risks a ban.
- Other mods that also need `dinput8.dll` have to move to their own loader.

## Credits

- Simplified Chinese text and font atlas: **Simplified Chinese Fonts and Texts with Translation Fixes** by 云端的往事, uploaded by Recurrere — <https://www.nexusmods.com/darksouls2/mods/1311>
- Mod Engine: Katalash — <https://www.nexusmods.com/darksouls2/mods/1817>
- Typefaces used by the source font pack: Dream Han Serif, Source Han Serif, Source Han Sans (SIL Open Font License)

## License

MIT for the bilingual merge and the area-name art. The Chinese text and the font atlas belong to their authors and are redistributed here as a dependency — see Credits.
