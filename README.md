# Dual Title — *DARK SOULS II: Scholar of the First Sin*

Simplified Chinese on top, English below. NPC dialogue, cutscene narration and area names.
Both language slots carry the same files, so the in-game language setting changes nothing.

## Install

Requires [ModEngine2 for DS2 SotFS](https://www.nexusmods.com/darksouls2/mods/1817).

1. Copy `dinput8.dll` and `modengine.ini` from ModEngine2 into the game folder — the one that contains `DarkSoulsII.exe`.
2. Copy the `mods` folder from this archive into the same place.

## Uninstall

Delete `mods\`, `dinput8.dll` and `modengine.ini`. No game file is modified.

## What changes

| Path | Content |
|---|---|
| `mods\menu\text\chinese\`, `mods\menu\text\english\` | 70 FMGs per slot. Simplified Chinese; the 27 dialogue and subtitle FMGs carry English on a second line. |
| `mods\menu\tex\icon\mapname\chinese\`, `...\english\` | 52 area-name banners, 3072×192 (2× vanilla), Chinese over English. |
| `mods\font\Chinese\` | Simplified Chinese font atlas. |

## Notes

- The game language can stay on Chinese or English — both slots hold the same files.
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
