# pl-localization — Polish game localization patch skill

> A combined edition that covers all 13 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building Polish translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files).

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly. Encoding, fonts, layout and grammar have been rewritten for Polish: the letters ą ć ę ł ń ó ś ź ż in Mazovia, CP852, cp1250 and UTF-8, glyphs with ogonki and strokes, long words and one-letter words at line ends, seven cases, gender agreement and numeral plurals in runtime-assembled text, player-gender strings, and register (ty, Pan/Pani).

*Przewodnik (po angielsku, z przykładami po polsku) do tworzenia spolszczeń anglojęzycznych gier na PC.*

## Contents

| File | What it covers |
|---|---|
| `pl-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | Polish letters and code pages (Mazovia, CP852, cp1250, ISO 8859-2), mojibake patterns, adding glyphs to game fonts, what the game's own text code breaks, AltGr input, text expansion, line breaking, numbers |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, style decisions, register, cases and agreement in assembled text, player gender, strings that must not be translated, LLM pitfalls, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character sheets and glossary errors, gender, case and numeral checks, what not to apply |
| `references/polish-notes.md` | Sourced facts: RJP/PWN rules, Microsoft/Netflix style rules, game and D&D terms, CLDR formats, code pages, keyboards, subtitles |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |

(`references/` means `pl-localization/references/`.)

`source-notes/pl-as-source.md` (outside the skill folder) collects notes for the opposite direction: translating games made in Polish into other languages.

## Usage

- **Claude Code**: put the `pl-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into Polish" or "zrób spolszczenie".
- **Claude apps (claude.ai etc.)**: zip the `pl-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work. The engine techniques transfer, but always verify on the actual game and edition.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose license allows it. Be especially careful with games that have online features.
- Respect the licenses of existing community translations (spolszczenia); use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_pl/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
