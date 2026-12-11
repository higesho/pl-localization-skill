# Investigation (engine identification, where text and fonts live, version differences)

Titles in parentheses are games where the technique was used in Japanese localization work; the techniques transfer to Polish.

## Identify the executable format and engine
The format decides the next steps, so check it first.

### DOS (bundled with DOSBox)
- **Watcom DOS/4G LE** (DOS/16M stub 0xf444)
  - Disassemble with `le.py` / `ledis.py`. Link addresses are e.g. code 0x10000, data 0x60000 (Al-Qadim, Fantasy Empires, Menzoberranzan, EoB3, HoMM1/2).
  - Some engines confuse the LE parser (DreamForge / Ravenloft). Fall back to file-offset patterns there.
- **Borland real mode + VROOMM overlays**: resolve the selector table (Dark Sun, Stronghold, Spelljammer).
- **EXEPACK** (Turbo Pascal, QuickBASIC)
  - The "RB" signature alone is not enough. Also check the entry code `8cc0051000` and relocs=0 (Gold Box).
  - Unpack inside the DLL and rebuild the MZ. Recompute minalloc.
- **Compressed exe that cannot be patched statically** (SEA-AXE / Hillsfar etc.): on every fopen, signature-search conventional memory and patch it there.
- **Setups where a TSR-style COM works**: MM2/MM3, Ultima V.

### Windows
- **ASLR**: check DllCharacteristics 0x40.
  - Without ASLR you can hook fixed addresses directly (Arcanum, FoT, HoMM3/4, Dungeon Lords).
  - With ASLR, rebase by `GetModuleHandle(NULL)-0x400000` (BTTF Ep3).
- **RTTI present**: find vtables by class name (Divinity II, KOTOR2).
- **COFF symbols present**: attach MinHook by symbol name (IVAN).
- **An open-source reimplementation exists**: use it as a guide to function addresses (arcanum-ce for Arcanum).
- **SteamStub** (the .text section is encrypted on disk)
  - If it is already decrypted at DllMain time, hook there (Interceptor, Eschalon).
  - If not, dump the running process to get addresses, then patch from a late_init triggered by e.g. the first Direct3DCreate9 call (SpellForce 2 FiD, BTTF, D2R).
  - Modifying the exe file makes it fail with "Application load error 3:0000065432". Patch in memory or use a proxy DLL instead (Mystara HD).
  - Launching the exe directly needs `steam_appid.txt` or env `SteamAppId`. Remove anything you placed after testing.
- **Packed exe**: IAT hooks still work (HoMM7).

### Newer engines
Look up per-engine cases in title-index.md.
- Infinity EE: BG/IWD
- Unity Mono: Fallout Shelter
- Unity IL2CPP: Wasteland 3
- Godot: Battle at Antares
- UE1: Enforcer
- UE3: HoMM7
- Odyssey: KOTOR
- Eclipse: Dragon Age
- Telltale: BTTF
- Electron: Emerald Woods
- id Tech 3: RTCW
- LEGO TT: the LEGO games

## Look for leftover localization support in the engine
Engines often carry support for languages that were never shipped, or that shipped on another platform. Check before building your own path.
- Hidden language slots (Mystara's language table had an unused index 5).
- Unused locale support in the exe (the BG2EE 2.7 exe already knew a font for a locale it did not ship). Look for locale codes such as `pl_PL`, `pl`, `PLK`, `POL`, or language ID 0x415.
- Remnants of an official localized release (LEGO Batman 3 had leftovers of an official Japanese version).
- Some games crash when the OS reports an unexpected language ID (LEGO Marvel, Batman 3 crashed on 0x411). In that case report 0x409 and put the Polish text into the English slot.
- Official Polish releases (boxed Polish editions from the 1990s on, consoles, other storefronts) are common. They can guide terminology (item, spell and place names players already know), but only check terminology; never copy their text.

## Where the text lives
**Search for "where it becomes a display string", not "where it is read from disk".** Examples: TxtToString (Elite), IL2CPP BuildLookup (W3), I2 LanguageSource (Fallout Shelter). Another option is to dump every English string from live memory and use that as the source text.

### Identify the drawing functions as a full set
Cover draw, putchar, char width, fit, wrap, linecount, line break and split together. With the full set you reach nearly all text (HoMM3: 9 functions, Divine Divinity: 9 functions, Fantasy Empires: all text through 3 functions). If you leave some out, English-specific handling survives there. For Polish this matters even more: fit, wrap and linecount must see the longer translated string with its long words, or text gets cut off or overflows its box.

### Sweep every text source
- The exe string pool, fixed-length tables in .data, archives, map headers, script messages.
- Save data. Beyond Divinity's quest text was inside data.000.
- Text baked into images.
- Real extraction misses:
  - Strings wrapped in colour codes (EoB1)
  - 4-character strings (EoB2)
  - Treating `<...>` as tags dropped 164 lines (HoMM6)
  - Wrong column number (all HoMM3 artifact descriptions stayed English)
  - Header section not extracted (HoMM4)
  - A game-specific call type missed (Geneforge)

### Known storage formats
- 7-bit packed: GPL / Al-Qadim, Krynn
- 6-bit packed with 0x80 as the length: ECL / Gold Box, DQK
- Westwood 2-character dictionary / bigrams: DragonStrike, Hillsfar
- XOR 0xDC: Menzoberranzan
- `+0x37` encoding: Dungeon Hack etc.
- Resources with an offset table (HACK.TBL): rebuild the table together with the data
- UFO's ENGLISH.DAT: table[i] points to string i-1 (watch the off-by-one)
- Custom archives: HoMM6 .orc (modified ZipCrypto), HoMM7 upk (LZO), LEGO GAME.DAT, Divinity II .dv2
- For ciphers whose key logic is hard to reimplement, call the game's own functions from the DLL to decrypt. For extraction, emulate them with unicorn (BTTF Ep5 Blowfish).

Packed and dictionary formats deserve a check for the Polish letters: a 7-bit or 6-bit alphabet, or a dictionary built from English letter pairs, may have no room for ą ć ę ł ń ó ś ź ż. See encoding-fonts.md.

### Where the fonts live
- Mac NFNT (SYSFILE.LIB / Al-Qadim)
- FONT resources inside GFF (Krynn)
- Rows on a screen GIF (Fantasy Empires)
- 8x8 font behind a far ptr (Gold Box)
- Inside the loader COM (Shadow Sorcerer)
- Scaleform/GFx swf (HoMM6, Divinity II)
- TMP/NGUI (Unity)
- ft2 textures (LEGO)

Wherever the font is, check that it has, or can be given, glyphs for ą ć ę ł ń ó ś ź ż and their capitals. See encoding-fonts.md.

## DOSBox addresses
DOSBox internal globals (CallBack_Handlers, cpu_regs, Segs, TLB, the DOS21 handler, GFX_StartUpdate/EndUpdate, RENDER) sit at different places in each build.

### Main build differences
- Steam 0.74-3: baseline
- GOG 0.74-2.1: +0xe000; IllegalHandler is -0x10
- SVN: +0x3b000
- Archives 0.74-3: +0x2020
- Steam 0.74 (some): Segs.val is 32-bit (segstep 4)
- Steam 0.72, inXile 0.74: separate tables

### Countermeasures
- Select the `g_builds[]` / `verify_dosbox()` table by DOSBox.exe md5 plus byte checks. Every new patch should include this dual-build check.
- Verify each address against the code that references it (Drakkhen's REF table).
- Install callbacks lazily: put them into a free CB_HANDLERS slot when the game EXE is first fopened (UFO).
- If you do not own the GOG version, borrow GOG DOSBox and test it with the Steam data (`win.py start gog`). State "GOG version itself not verified" in the readme.

## Find functions and data by pattern
- If the game may be updated, do not hard-code addresses. Search with signatures that mask fixups and rel32 (`msig.py`, `sigs.py`, `find_code`).
  - Try the fixed address first; if it misses, search the executable section for a unique hit (Dragonshard, the ToEE UI-scale float).
  - Use search-based hooks for early-access games (Emerald Woods).
- After a game update, check the hook sites with `check_exe.py` (Elite).
- At startup, compare the bytes at the hook sites and do nothing on an unknown version (Eschalon's game_ok).
- The same source compiled differently will not match the same signatures (TFTD differs from UFO).

## Sweep versions and variants
- Steam/GOG/Epic, Classic/DC, Aspyr releases, fan patches (MOO2 1.51), unofficial patches (Arcanum UAP).
- Mods: HoMM3 HD Mod copies the exe, so you cannot rely on the exe name; it has its own #en.ini. HoMM7's H7.5 and UCP ship their own packages without INT.
- With or without DLC (Dredmor).
- Identify versions by size + CRC. Keep a diff script ready for when a new version comes out (BaA's baa_update.py).
- State unsupported versions on the page (Geneforge GOG/Epic).

## Copy protection
- Look at the comparison code first. If the Steam/GOG release has already disabled it, there is no need to show the answer (MOO1, Spelljammer, Al-Qadim etc.).
- If it is active, decode the answer from the game data and display it, e.g. "(Resposta: …)" (RoA2's PASSWORD.DAT, Gold Box, Krynn, DragonStrike, Stronghold, Ravenloft).
- If the answer is a word the player must type, keep the English word the game compares against; translate only the prompt around it.
- In tests, get past it with the answer written to the log.

## Investigation tools
- peek.py: inspect memory
- stacks.py: inspect the stack
- eip.py: identify where a frozen game is stuck
- tdis.py, ledis.py, fdis.py: disassembly
- dbxmap.py: map DOSBox addresses
- RAM layout table: prevents buffer overlap (in Dragon View the name buffer overlapped the glyph buffer). Longer Polish strings make overlaps more likely, so size each buffer for the longest translation.
