---
name: pl-localization
description: Step-by-step guide for building Polish (pl-PL, polski, polska wersja językowa) translation patches for English PC games. Targets DOS/DOSBox games, native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). Covers engine identification and choosing an injection method, Polish letters (ą ć ę ł ń ó ś ź ż) in Mazovia/CP852/cp1250/UTF-8 and in game fonts, text expansion and line breaking (one-letter words, hyphens), Polish grammar in runtime-assembled text (seven cases, gender agreement, numeral plurals, player gender), LLM-assisted parallel translation with glossaries and style sheets, bilingual review, test harnesses, pre-release checks and handling player bug reports. Use for requests such as "translate this game into Polish", "make a Polish patch", "spolszczenie gry", "tłumaczenie gry na polski", "fix a bug in the Polish patch".
---

# Polish Game Localization Patch Skill

A guide for turning English PC games into Polish with a patch. It was derived from a skill written after localizing about 100 games into Japanese: the engine-level techniques (finding text, injecting it, testing, releasing) carry over directly, while encoding, fonts, layout and grammar were rewritten for Polish. Game titles in parentheses name the game where a technique or lesson came from; use them as leads when you meet a similar engine.

## Rules

1. **Never overwrite the game's files.** Removing the patch DLL or data must bring back the English game. Keep the translation outside the DLL where possible, as UTF-8 text the players can edit. If the game already has an override mechanism that needs no DLL, use it first.
2. **Never ship the original program or data.** Ship images as diffs (XOR etc.) restored at run time, or generate them at run time.
3. **Draw distributed glyphs and images only with freely licensed fonts** (SIL OFL and similar, e.g. Noto, Lato). Include the license text and credit it in the readme. Do not use commercial fonts bundled with the OS or office software.
4. **Do not translate strings the game compares or parses**: command words, keywords, resource IDs, strings used to build file names, save-folder names, cheat codes. Translate them only at draw time (references/translation.md, "Strings the game compares").
5. **Every menu item keeps a working hotkey.** Reassign keys from letters of the translated label, unique within each menu, and never use Polish letters as keys (they need AltGr). Before release, press every key of every menu in the real game, and finish character creation.
6. **Never print riddle answers outright.** Offer multiple choice with plausible decoys plus "type it yourself". Manual-lookup copy protection is the opposite: showing the answer is fine. If the shipped build already accepts any answer, nothing is needed; check the comparison first.
7. **Supply all 18 Polish letters in every font, capitals included.** ą ć ę ł ń ó ś ź ż and Ą Ć Ę Ł Ń Ó Ś Ź Ż. Never ship Polish without diacritics, and never let ł become l or ż become z.
8. **Treat grammar in assembled text as a first-class problem.** Polish nouns inflect for seven cases, and verbs and adjectives agree in gender and number; numerals pick one of three plural forms. Give names and items case and gender data, write whole sentences, and test the slots with feminine, masculine-personal and plural values.
9. **Do not disturb the person using the PC.** During tests do not bring the game to the foreground, move the real mouse or go fullscreen. Inject input in the background and capture the screen without taking focus (references/testing.md). If foreground input is unavoidable, ask first.
10. **Keep test code out of release builds.** Guard it with `#ifdef <PREFIX>_TEST` and build it only with `build.bat test`. Give every PE you ship a VERSIONINFO resource (author, project URL, language 0x0415 Polish, code page 1250). Test code and missing VERSIONINFO invite antivirus false positives.
11. **A proxy DLL forwards every export of the real system DLL** (winmm has 192). Generate the list from the real DLL; never hand-pick. A partial list breaks other system DLLs that import from it on users' machines.
12. **Write scripts containing backslashes with a file-writing tool**, not a shell heredoc, which mangles `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
13. **Ask before downloading** fonts, mods, packages or any other external files.
14. **For games with online features, read the EULA first** (translation, modification, mods, server communication) and make sure data sent to servers stays identical to the English game.
15. **Write the Polish that Polish players actually use.** Use Polish vocabulary, Polish address forms (ty toward the player in games; Pan/Pani, Wasza Wysokość where the setting calls for them) and Polish conventions („ ”, 12 345,5, 31.12.2026). Use gendered forms naturally: characters keep the gender the original gives them, and every line that marks the player's gender (Znalazłeś/Znalazłaś, Pan/Pani) gets one string per gender. Do not flatten sentences into neutral or impersonal wording to avoid gender, and do not adopt inclusive-language forms as a default.

## Workflow

```
0 Triage → 1 Investigation → 2 Injection method → 3 Encoding, fonts, layout
 → 4 Extract, translate, merge → 4b Bilingual review → 5 Testing
 → 6 Pre-release checks → 7 Bug reports
```

Details live in references/. Read only what the current stage needs.

| Stage | Read |
|---|---|
| 0–1 Investigation, versions, engine identification | [references/investigation.md](references/investigation.md) |
| 2 Injection methods | [references/injection.md](references/injection.md) |
| 3 Encoding, fonts, line breaking, text expansion | [references/encoding-fonts.md](references/encoding-fonts.md) |
| 4 Translation pipeline, register, grammar of assembled text | [references/translation.md](references/translation.md) |
| 4b Bilingual review (meaning, register, glossary, agreement) | [references/review.md](references/review.md) |
| Sourced facts: spelling rules, UI conventions, game and D&D terms, locale formats, code pages, keyboards, subtitles | [references/polish-notes.md](references/polish-notes.md) |
| 5 Test harness | [references/testing.md](references/testing.md) |
| 6–7 Pre-release checklist, bug reports | [references/release.md](references/release.md) |
| Find cases by engine | [references/title-index.md](references/title-index.md) |

### 0. Triage
- Identify the editions: Steam, GOG, Epic, classic vs. remaster, fan patches and mods.
- Look up the same engine or sister titles in [references/title-index.md](references/title-index.md). Translations of sister titles can be reused by exact English match.
- Check for existing official Polish releases and community translations (spolszczenia). Use them for terminology only, and respect their licenses.
- For games with online features, read the EULA (rule 14).

### 1. Investigation
- Create a work folder inside the game folder (e.g. `_pl\`) with `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Keep findings in a notes file, one section per edition.
- Identify the executable format: for DOS, Watcom LE, Borland, EXEPACK, Turbo Pascal; for Windows, 32/64-bit, ASLR, SteamStub, RTTI. Identify the engine.
- Find the text storage format and the fonts. Identify the whole set of drawing functions (draw, width, wrap, line break).
- Text rarely lives in one place. Check exe strings, data files, save data, maps, scripts and text baked into images.
- Check early whether the fonts already contain Polish letters, and which code page the text path assumes (cp1252 cannot carry Polish).
- Find how sentences with inserted names and numbers are built; those templates decide how much grammar work the patch needs.

### 2–3. Choosing the approach
1. Consider injection methods in this order:
   1. Override without a DLL
   2. File redirection through a proxy DLL
   3. Replacement at load time
   4. Replacement at draw time (hash of the English string → translation)
2. Choose the byte encoding from what the game's text path and fonts can carry: UTF-8/UTF-16 where supported, cp1250 for ANSI paths, Mazovia-style or custom codes for DOS fonts (CP437 and CP850 lack 16 of the 18 letters). Freeze any custom mapping in a file.
3. Plan for longer text and long words: relocate strings out of fixed-size slots, widen boxes where the layout is data-driven, keep one-letter words off line ends, define standard abbreviations.

### 4. Translation
1. extract (with per-string length limits and the slots of each template)
2. chunk (dialogue order, with speakers)
3. Translate in parallel with LLM subagents, attaching the glossary (with gender and case forms) and the style sheet. Decide proper nouns and the character sheet (gender, address toward the player ty/Pan/Pani, speech style) first with a stronger model; translate the body with a lighter model.
4. check_chunk (placeholders, tags, length, leftover English, missing diacritics, numeral and gender lint)
5. merge (priority: fixes.json, then automatic fixes, then out/)
6. postfix (term normalization, including inflected forms)
7. make_data / make_font
8. build
9. **Bilingual review**: compare against the source line by line and re-check the character sheet, glossary, meaning, case and agreement ([references/review.md](references/review.md)). Do not release on format checks alone.

Share one glossary across a series.

### 5. Testing
- Test builds get a unique window title, input through shared memory, and a drawn-text log (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation: look for lost diacritics, boxes in place of letters, clipped marks on capitals and ogonki, truncation, overflow, and wrong forms in assembled sentences.
- After testing, restore cfg files, saves, registry entries, placed DLLs and steam_appid.txt.

### 6. Pre-release checks
- Complete the checklist in [references/release.md](references/release.md). Distribution and hosting are out of scope.

### 7. Bug reports
- Try to reproduce first. Even without a reproduction, fix it if the cause is plausible. Suspect differences in the reporter's setup (edition, mods, settings, non-ASCII paths, DLC, system code page, keyboard layout).
- After a fix, look for the same cause elsewhere: other patches using the same engine or encoding, and every instance of the same code pattern.
- Add lessons that generalize to the references of this skill.
