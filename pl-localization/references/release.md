# Pre-release checks and handling bug reports

Distribution itself (hosting, release pages, announcements) is out of scope here. This file only covers how to verify the quality of what you ship.

## Pre-release checklist

### Build
- [ ] The build is clean, with no test code.
  - Search the DLL for strings to confirm no test identifiers, cmd.txt or log strings remain.
  - Make the zip-building script refuse a test DLL.
- [ ] Your own PE files have VERSIONINFO, no RWX sections, and as few raw English strings as possible.
- [ ] A proxy DLL has the same number of exports as the real one (192 for winmm).
  - With the proxy loaded first, confirm that LoadLibrary of other system DLLs such as dinput.dll still succeeds.
- [ ] For DOSBox titles, checks for every DOSBox build (Steam, GOG, SVN, ...) are in place.
- [ ] A version check is in place, and the patch does nothing on an unknown version.
- [ ] dbg() disappears together with its arguments in the release build, so never put calls with side effects in dbg() arguments.

### Text and fonts (Polish)
- [ ] Every font and size the game uses has all Polish glyphs, capitals included: ą ć ę ł ń ó ś ź ż and Ą Ć Ę Ł Ń Ó Ś Ź Ż (plus „ ” – — if the translation uses them). Check the small fonts too (status lines, numbers, tooltips), not only the dialogue font.
- [ ] Marks on capitals (Ć Ń Ó Ś Ź Ż) and the ogonki of ą ę Ą Ę are not clipped at the top or bottom of the glyph cell (testing.md, "Polish checks on drawn text").
- [ ] Sentences with inserted names, items and numbers were read in the game with feminine, masculine-personal and plural values, and numbers 1, 2, 5, 12, 22 (case, agreement, numeral forms).
- [ ] Worst-case-length strings fit their boxes and buttons: the longest string per box, the longest names inside templates, maximum-digit numbers. overflow.txt is empty or every entry is accepted on purpose.
- [ ] Hotkeys are reassigned to letters of the translated labels, with no duplicates within a menu. If a key is compared in code and cannot be changed, show the original key letter in front of the label instead. Either way, every key still triggers the item it names.
- [ ] Typed input (character names, riddle and copy-protection answers, save names) accepts Polish letters typed with AltGr, or the patch accepts the spelling without diacritics too and the readme says so. AltGr+letter does not trigger a game hotkey.
- [ ] All-caps text shows Polish capitals correctly (no lowercase ż or ł in an uppercase heading).
- [ ] Lines that mark the player's gender (Znalazłeś/Znalazłaś, Pan/Pani) were checked with a male and a female character.

### In-game checks
- [ ] **Every hotkey in every menu was pressed.**
  - Take character creation all the way to the end. Check that each translated item shows its key letter.
  - Open at least one script-driven choice menu (such as the first-town destination) and compare its buttons with the English game.
  - Translating while the game is still assembling a button row (sprintf and the like) loses the initial letter. Add the initial at draw time.
- [ ] **One conversation was played from start to finish**: line appears, choice made, reply appears, window closes.
- [ ] **Drawn text was read at native size and compared with the translation.**
  - Read at least one confirmation dialog, one help or reference text, and one long description.
  - If the drawn log allows automatic comparison, do that too.
- [ ] Command words the game compares in code are not translated (translation.md).
- [ ] Riddle answers are not printed. Copy-protection answers are shown (not needed if the store version already disabled the check).
- [ ] Tested with the settings players actually use.
  - Example: HoMM3's HD Mod defaults to mode 5 (32-bit colour), which was not the mode used in testing.
  - Also test without DLC, with mods, derived editions, the GOG version, and each scaler.
- [ ] Works with non-ASCII paths.
  - Players' user names and Documents folders often contain Polish letters (e.g. "Łukasz", "Użytkownik"). Reproduce with a fake Personal folder in a test registry.
  - Non-ASCII file names passed to A-family APIs get garbled. Convert to W-family APIs (SetCurrentDirectoryA included).
- [ ] Save compatibility was checked.
  - Custom glyph codes are fixed, so saved text stays readable across versions.
  - Either text is converted back to English when saving, or only the display is translated.
  - The behaviour after removing the patch was checked and written in the readme.
  - Any feature that does not work with old saves is announced.
- [ ] Every text kind skipped during extraction was listed and checked one by one.
- [ ] Images were inventoried, and places where baked-in English was left are listed in the readme.
- [ ] The release zip was extracted, installed exactly as its instructions say, and launched (smoke test).
  - If the release DLL's window appears and steals focus, do the in-place launch check with the test DLL. Load the release DLL with the 32-bit `C:\Windows\SysWOW64\rundll32.exe "<dll>",<export name>` and confirm exit code 0 (Syberia).
- [ ] No path inside the zip contains `\`. Confirm that `python -c "import zipfile,sys;print([n for n in zipfile.ZipFile(sys.argv[1]).namelist() if chr(92) in n])" X.zip` prints an empty list. A zip with `\` separators opens in 7-Zip and Expand-Archive but other extractors report it as corrupt (reported for Eschalon Book I).
- [ ] Test cleanup was done (last section of testing.md).
- [ ] The previous release's zip and DLL are archived.

## What goes into the release
- **Zip contents**
  - The patch DLL or data.
  - A readme, saved as UTF-8 (with BOM, so old Notepad versions show the Polish letters) and CRLF.
  - Font licence texts (OFL.txt etc.).
  - Modified source code, if you modified a GPL engine.
- **Building the zip**
  - Prefer ASCII-only file names inside the zip (e.g. `CZYTAJ.txt`, not `PRZECZYTAJ_MNIE_Ł.txt`). If a name must contain Polish letters, store it as UTF-8 with the UTF-8 flag set (Python's zipfile does this automatically); never write cp1250/cp852 names with the UTF-8 flag, or vice versa, since extractors will garble them.
  - Do not use PowerShell's Compress-Archive: it writes `\` as the path separator.
  - Check that files the release script does not pick up (extra DLLs etc.) are not missing.
- **For an update**, start from the previous release zip and replace only the changed files. This causes fewer accidents.
- **What the readme says**
  - Overview, how to install, how to uninstall (deleting the files restores English).
  - Style choices players notice: stat abbreviations (PŻ or PW), how the game addresses the player.
  - Supported versions and what is untested (e.g. "the GOG version itself is untested").
  - Known issues. Before listing one, zoom in on the English game and check whether it happens there too. There have been cases where a "known issue" also occurred in the original.
  - Workarounds, e.g. how to type names if Polish letters cannot be entered.
  - Credits.
  - A sentence saying the release contains no program or data from the original game.
- **Screenshots**
  - Focus on real play screens: title screen, field, combat.
  - Capture DOS games at native resolution. Shrinking an upscaled image drops every other line.
  - Blur any personal information such as the Steam user name.

## Handling bug reports
1. Read the report and try to reproduce it. Even if it does not reproduce, fix it if there is a plausible cause. Suspect differences in the reporter's environment (version, mods, settings, paths, DLC, system locale/code page).
2. Find the cause. For random problems such as a struct overflow, read the code instead of bisecting.
3. After fixing, **look sideways for the same cause elsewhere.**
   - Other patches using the same engine or the same encoding.
   - Every place with the same kind of code (fixed-length copies, uppercasing, control codes, shared pointers, ...).
   - A rendering quirk found in one port means checking every related patch.
4. Bump the version and record the changes. Reply to the reporter or close the issue only after confirming with the person you work for.

### Prevention lessons from past reports
| Symptom | Kind of cause | Prevention |
|---|---|---|
| Character creation never finishes / cannot leave town | Hotkey letter lost / translated while the button row was being assembled | Press every key, add initials at draw time |
| Menu key triggers the wrong item | Duplicate hotkeys after translation | Check for duplicates per menu |
| Conversation does not advance | A command word (END/CLOSE) was translated | Find every strcmp target in the exe |
| Almost all text garbled | A control code swallowed the next byte / Polish-letter bytes ≥ 0x80 collide with the game's control or escape codes | Read at native size, compare with the drawn log, map the letters to codes the game treats as plain text |
| Polish letters shown as ?, a box, the bare letter or ¹ ¿ ³ | The font lacks the glyph / code-page mismatch (Mazovia vs CP852 vs cp1250 vs cp1252, UTF-8 read as ANSI) | Glyph inventory per font and size, diacritic count check in the drawn log, mojibake table in encoding-fonts.md |
| Polish letters wrong in all-caps text | toupper / C-locale uppercasing, `& 0xDF` | Custom uppercase table, or NOP the uppercasing |
| Marks on capitals or ogonki cut off | Glyph cell or line height too small | Zoomed native-size check of capitals, adjust glyph design or line spacing |
| Class names etc. cut off or garbled | Fixed-length copy / first-N-bytes slice (a cut in a UTF-8 sequence breaks the letter) | Know each field's byte limit, unique abbreviations, assert lengths at build time |
| A different text appears | Shared pointer / missed mid-string reference | Slot check, search for mid-string references |
| Clicks do nothing | The trailing mask was dropped when an image was rebuilt | Keep trailing data |
| "Disk full" / garbled folder names | Save-folder name was translated / A-family API used | Keep folder names in English, use W-family APIs |
| Typed name or answer rejected / AltGr fires a hotkey | Input filter accepts only A–Z / keys read as Ctrl+Alt | Read WM_CHAR, widen the filter or accept spelling without diacritics, document it |
| Wrong case or gender in a sentence ("Znalazłeś tarcza", "5 monety") | Template filled with a nominative or a fixed ending | Case/gender tables, plural keys, per-gender strings (translation.md) |
| Does not start / DLL error | Missing exports / a compatibility shim loads DLLs early | Forward every export, test LoadLibrary |
| Antivirus false positive | Test code, RWX, raw English strings | Clean build, VERSIONINFO, translation in external files, scan locally before release |
| Some text still English | Extraction gap (wrong column, misjudged tag, mod package) | Validate column layout, list skipped kinds, scan every package |
| Garbled text after a movie | GL context recreated | Separate texture-name ranges, rebuild on width check |
| Text does not fit / disappears | Overflow of a fixed rectangle (Polish is longer, with long words; short labels grow most) | Shrink, clip, abbreviate, overflow log |
