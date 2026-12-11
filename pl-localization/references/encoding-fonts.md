# Encoding, fonts, glyphs, and line breaking

> The game titles cited in parentheses come from earlier Japanese localization work. The engine lessons carry over; the Polish-specific parts are sourced in [polish-notes.md](polish-notes.md).

## Character set to support
- **Letters:** ą ć ę ł ń ó ś ź ż and the capitals Ą Ć Ę Ł Ń Ó Ś Ź Ż: 18 glyphs beyond ASCII, capitals included (ALL-CAPS headings, names such as Łódź, Śląsk).
- **Glyph shapes that go wrong:** ą ę carry an ogonek (a hook below, on the right side of a and e); ł Ł carry a stroke through the stem; ć ń ó ś ź carry an acute (kreska); ż carries a dot. ź and ż are different letters and both are needed. A borrowed Latin-1 font gives ó only.
- **Symbols:** „ ” for quotes (low-high; « » or » « inside), – (en dash) and — (em dash): Polish prose starts dialogue lines with a dash, so the dash glyph is frequent. Ellipsis … or three dots. Straight ASCII quotes and hyphens are acceptable fallbacks; decide once per title and record it in the glossary.
- **Scan the whole translation** (including strings that live in the exe) for every character outside the planned set, and fail the build on any miss. A single unplanned character shows up as a blank or a garbled glyph (LEGO SW).

## Choosing the byte encoding
- **Start from what the game's text path and font actually support**, not from what the OS supports. Dump the font and test one string with each letter before writing anything.
- **UTF-8 / UTF-16 engines** (Unity, Unreal, Infinity EE, Electron, most modern code): the encoding is solved; only glyphs may be missing from the atlas.
- **Windows ANSI games:** a cp1252 (Western) game cannot carry Polish: only ó Ó exist there. Polish Windows uses cp1250 (Central European). Either make the text path use cp1250 with a font that has the glyphs, or map Polish letters to byte codes the game's font can be given (custom mapping below). Check MultiByteToWideChar and the A-family APIs (next section).
- **ISO 8859-2** (old Unix and web material) differs from cp1250 for ą ś ź Ą Ś Ź and has no „ ” – … at all. Do not assume one when reading the other's files.
- **DOS games and CP437/CP850:** only ó (and Ó in 850) exist; the other 16 letters are missing. Options:
  - **Mazovia** (the de facto Polish DOS encoding): keeps every CP437 box-drawing and block glyph and puts the Polish letters over Western accented letters: 86 ą, 8D ć, 91 ę, 92 ł, A4 ń, A2 ó, 9E ś, A6 ź, A7 ż; 8F Ą, 95 Ć, 90 Ę, 9C Ł, A5 Ń, A3 Ó, 98 Ś, A0 Ź, A1 Ż. It is the natural custom mapping for a CP437-derived font. Variants exist (ś at 9D; Fido ć/Ć at 87/80); state which one you use.
  - **CP852** (DOS Latin-2) has every Polish letter but replaces 20 CP437 box-drawing/block glyphs. It matters only for the VGA text-mode font; graphics-mode games draw from their own font table, whose layout is the real encoding.
  - A custom mapping is often simpler (next point).
- **Custom mapping into free slots** when the font is ASCII-only or the high half is taken:
  - Exclude every code the engine treats specially: string terminators, color and hotkey markers, format characters (`%`, `^`, `@`, `~`), 0xFF and other sentinels (Ultima V lost an NPC action code that was written as 0xFF), codes that skip the following byte (MOO2's 0x1F), tile and rune codes that share the range (Ultima II, Ultima V).
  - Prefer the cp1250 codes when they are free; the text files then stay readable in an editor set to Central European.
  - If slots are very scarce, assign the most frequent letters statically (MM2, Stronghold): ę ą ó ł ż ś ć ń are far more frequent than ź and the capitals. Composite the rest (see below), or assign glyphs dynamically to a small ring of slots at draw time (Gold Box, Krynn, Wasteland).
  - Never fall back to Polish without diacritics ("bez polskich znaków"); it reads as an error today.
- **Freeze the mapping in a file (codes.json).** If a rebuild reassigns codes, names stored in save files turn into garbage (BaA, Apocalypse).

## Mojibake patterns (recognize the cause from the symptom)
Test phrase: "zażółć gęślą jaźń".
- `zaÅ¼Ã³Å‚Ä‡` — UTF-8 read as cp1252.
- `zaĹĽĂłĹ‚Ä‡` — UTF-8 read as cp1250.
- `za¿ó³æ gêœl¹` — cp1250 read as cp1252 (the classic ¹ ¿ ³ œ Ÿ look).
- `gę¶l± jaĽń` — ISO 8859-2 read as cp1250; the reverse silently loses ś ą ź.
- Box-drawing characters where letters should be — CP852 or Mazovia read as CP437, or cp1250 read as CP852.

## What the game's own text code breaks (search for all of it)
- **Case conversion:** toupper/tolower, CharUpperBuff, `add/sub 0x20`, per-byte uppercase tables. In the C locale Polish letters stay lowercase ("MIECZ żYWEGO OGNIA"). In cp1250 `sub 0x20` happens to work for ć ę ń ó but not for ą/Ą (B9/A5), ł/Ł (B3/A3), ś/Ś (9C/8C), ź/Ź (9F/8F), ż/Ż (BF/AF), and it garbles Mazovia/CP852 completely. Find every call site and patch it to a correct table or a no-op (HoMM1/2, ToEE, Apocalypse, Dungeon Lords).
- **Signed bytes:** `movsx`, signed `isalpha`/`isalnum`, `cbw` make 0x80 and above negative, so Polish letters index outside tables or count as separators. Change to `movzx` or route every site through a callback (Menzoberranzan had 11 sites; HoMM4, Krynn).
- **MultiByteToWideChar(CP_ACP)** and the A-family APIs depend on the player's system code page. They work on a Polish Windows (1250) and break on Western locales (1252) or with the UTF-8 beta option. Pass the code page explicitly (Divine Divinity, ToEE). Save and file names built from player text need the same care (HoMM3 had to move to W APIs).
- **C-locale `wcstombs` / `wctomb`:** non-ASCII becomes empty or "(null)" (FoT, SpellForce).
- **Input filters and AltGr:** name entry often accepts only A–Z. Polish players type ą ę ł… with AltGr (right Alt) on the programmers' layout, and Windows reports AltGr as Ctrl+Alt. Games reading scan codes or WM_KEYDOWN see "Ctrl+Alt+A", not ą, and may fire a Ctrl or Alt hotkey instead. Either widen the filter and read WM_CHAR, or keep entry ASCII-only and say so on the page. Never bind patch functions to Ctrl+Alt+letter or Right Alt+letter.
- **Sorting and comparison:** strcmp sorts Ł after Z; case-insensitive compares miss Polish pairs. Matters for sorted lists and for typed commands or passwords the game compares (keep compared words untranslated unless the comparison is patched too).
- **Fixed-byte copies:** strncpy, `%c%c%c`, "first 3 characters of the name" truncate mid-character in UTF-8. With one-byte codes they are safe but can still collide (Kapłan/Kleryk both become "K"). Check every slice and guard it with a build-time assert (MM2, MM3, Stronghold).
- **Shadow passes:** engines that draw the text several times for a shadow or outline must apply the mapping on every pass (MOO2).

## Supplying glyphs
- **Draw into the existing bitmap font, matching its style:** same cell, same stroke weight, same shadow or outline. Make the font draw the glyph through the game's own routine so color and shadow come for free (HoMM4, Divine Divinity's shadow font). To get the text color, draw a known glyph once and read the pixels back (Interceptor).
- **Compose at draw time when slots are scarce:** draw the base letter, then the mark as a small overlay at a per-letter offset: acute for ć ń ó ś ź, dot for ż, ogonek below-right for ą ę, a short diagonal stroke across l and L for ł Ł. Works for DOS fonts with only a handful of free codes.
- **Marks need room.** Acutes and the dot fit above lowercase letters but rise above cap height on Ć Ń Ó Ś Ź Ż; the ogonek needs a descender row. Options, in order of preference:
  1. Shorten the capitals by one pixel in the whole font so marks fit.
  2. Squeeze the mark to one pixel high, or let it touch the letter.
  3. Raise the line height if the layout allows (and fix everything positioned from it; see below).
  4. Never drop the marks: "zolw" for "żółw" is a spelling error, and ł→l can change the word (łapa/lapa). If a capital truly cannot fit, draw a narrower mark.
- **Atlases (modern engines):**
  - Add glyphs per texture and recalculate the UVs of the original glyphs (SpellForce). Enlarge the font page (Dragonshard), merge pages at runtime (Enforcer), or composite into an existing font (Elite's DefineFont3).
  - Enlarging the font file overflowed a fixed buffer; leave the file alone and swap the font in at the setup function. Fill unused cells with space records; zero-width records broke loading (Demon Stone).
  - GL: keep a glyph cache per context, use a reserved texture-name range, and regenerate when widths change (KOTOR).
  - After building an atlas, decode it and compare it with the original; new glyphs must not overlap existing ones (LEGO LOTR).
- **Runtime OS fonts** avoid distributing a font at all (TMP CreateFontAsset in W3, CreateDynamicFontFromOSFont in Fallout Shelter).
- **Missing glyphs often fail silently:** the game skips the character, prints "?", or falls back to an English font. Test every letter in every font size the game uses (Grimoire).

## Fonts (free licenses only)
- **Only SIL OFL or similarly free fonts** for anything distributed: glyphs drawn into bitmap fonts, atlases, and re-rendered images. Never Windows or other commercial fonts. Credit the font and include its license text.
- **High-resolution text and images:** Noto Sans / Noto Serif, Lato (OFL; by a Warsaw designer), Source Sans 3, PT Sans / PT Serif, Fira Sans. The GUST e-foundry fonts (Antykwa Toruńska, Antykwa Półtawskiego, Kurier, Iwona) are traditional Polish faces under GUST licenses; read the package license before shipping.
- **Small pixel sizes:** drawing ą ę ł… by hand in the game's own style usually looks better than swapping the font. Pixel fonts that list "latin-ext" (Silkscreen, Press Start 2P, VT323) usually include Polish, but check ą ę ł ź ż one by one. GNU Unifont (OFL) covers everything at 8x16.
- **DOSBox high-resolution overlay** (Drakkhen, Arena, MOO1): rarely needed, but an option when an 8px font cannot hold marks on capitals; draw sharper glyphs over the scaled output at recorded positions.

## Advance widths and metrics
- **Proportional fonts need width-table entries** for every new glyph; a missing entry often defaults to 0 (letters overlap) or to the full cell (gaps).
- **Know who adds letter spacing.** Some engines advance by ink width (Infinity EE); some add their own spacing on top of the advance (LEGO ft2). Set the advance accordingly.
- **Baselines:** Scaleform places the baseline at hhea ascent; without adjusting ascent/descent, descenders were clipped (HoMM6). The ogonek is a descender.

## Text expansion and layout
- **Polish is longer than English, and its words are long.** Measured on Minecraft and Steam strings: about +7–16% characters overall, +25–30% for labels up to 10 characters (polish-notes.md). Wrapped text needs more lines than that, because long words leave ragged lines; IBM's table (+100–200% up to 10 characters) is the safe budget for buttons.
- **Detect overflow, don't guess:** log each drawn string with its box width, list the overflows, then check them at full size in screenshots.
- **Fixes, roughly in order:** rephrase shorter (with the translator), allow an extra line, widen the box when the layout is data-driven, condense the font or reduce letter spacing, shrink the em until it fits and clip to the window so nothing disappears (Arcanum).
- **Two wrap functions:** if one measures the box and another draws, patch both, or the last line gets cut (Al-Qadim).
- **Changing line height** means fixing everything positioned from it, such as button y coordinates (EoB1).
- **Abbreviations** for tight fields: poz. (poziom), maks., min., godz., szt.; for stats the title's own set (PŻ or PW, PD, KP). An abbreviation ends in a consonant and keeps the spelling (godz., not godź.); no period when it ends with the word's last letter (nr, dr). Keep each abbreviation in the glossary and use it everywhere.
- **Concatenated strings:** templates like "%s %s %s" assume English word order and no case or gender. Reorder and give the parts case and gender data (Beyond Divinity, Divine Divinity, SpellForce 2; see translation.md).

## Line breaking
- **Space-based wrapping works**, with two Polish refinements:
  - **One-letter words** a i o u w z should not end a line (PWN: in lines over ~40 characters, and always in titles and headings). Glue the one-letter word to the next with U+00A0 if the font and wrap treat it as a non-breaking space, or with the engine's own glue character, or teach the wrap function that "w␠" never ends a line. In narrow bubbles at least keep it in headings and titles.
  - **Hyphens:** a compound broken at its hyphen repeats the hyphen on the next line (biało- / -czerwony). Engines do not do that; the safe choice is not to break at hyphens at all.
- **Do not let the engine hyphenate Polish words** by English rules. Switch automatic hyphenation off, or give it Polish rules (no splitting of sz rz cz ch dz dż dź, one-syllable words or acronyms).
- **Numbers and units stay together:** "20 000", "60 ml", "1945 r." with a no-break space.
- **Bytes vs characters:** wraps that count bytes break UTF-8 lines early (each Polish letter counts as 2) and can split a character in half. Patch the count, or measure in pixels.
- **Hard line breaks:** some engines stop auto-wrapping when a string contains `\r\n` (LEGO); keep the original newline convention.

## Numbers, dates, ordinals
- **Only if the engine formats them itself; otherwise leave the game's output alone.**
- Decimal comma; thousands separator a no-break space, not used for four-digit numbers: 1234,5 but 12 345,5 (CLDR). Never a comma or period for thousands.
- Currency after the amount: 1234,56 zł; percent with no space: 50%.
- Dates: 31.12.2026 (CLDR d.MM.y), 31 grudnia 2026 (genitive month), 11 XI 1918 with Roman months. Months and weekdays in lower case.
- Time 18:30 (CLDR); "14.15" is also used in subtitles and prose.
- Ordinals: "1." with a period (na 3. poziomie); "Poziom 3" needs none (a cardinal). Roman numerals take no period (XV wiek).
