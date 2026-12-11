# Case index by engine and technique

Use these tables to find earlier work on the same engine or with the same technique as a new title. Wherever a reference file cites a title in parentheses, the concrete technique is described there.

> **Note.** These titles were localized into **Japanese**. The engine-specific techniques (injection method, hook points, file formats, archive rebuilding, test harness) transfer directly to a Polish patch. The encoding and font notes do not: Japanese needed double-byte encodings, large glyph sets and hi-res overlays, while Polish needs 18 extra Latin letters (single-byte in cp1250 or Mazovia), usually drawn into the game's own font. See encoding-fonts.md for the Polish side.

## DOS games under DOSBox (winmm.dll proxy in the DOSBox folder)
| Kind | Titles | Main techniques |
|---|---|---|
| Gold Box (Turbo Pascal, ECL scripts) | Pool of Radiance and the other Gold Box games | Unpack EXEPACK inside the DLL, allocate glyph codes dynamically (LRU) for characters the font lacks, keep hotkeys |
| Krynn / Dark Sun (Borland, GFF, 7-bit compression) | Champions / Death Knights / Dark Queen of Krynn, Dark Sun 1/2 | Do not translate command words compared with strcmp, do not translate while button rows are assembled; 7-bit text cannot hold Polish letters directly, so they need escape or remapped codes |
| Westwood | Eye of the Beholder 1/2, DragonStrike, Lands of Lore | Draw-time FNV hash table, two-character dictionary, voice file names derived from the English name |
| SSI Watcom LE games | EoB3 (AESOP), Dungeon Hack, Menzoberranzan | LE analysis, turn every movsx site into a callback |
| Dragonlance silver box | Shadow Sorcerer, Dragons of Flame, Heroes / War of the Lance | QuickBASIC EXEPACK, 7-bit data, Mode X sprites |
| GPL (Mac NFNT fonts) | Al-Qadim | Move strings to unused space, there are two wrap functions |
| DreamForge | Ravenloft (both games) | Prose drawn in a 320x400 mode with a custom font, do not hook a shared exit point |
| Other SSI | Spelljammer, Stronghold, Fantasy Empires, DeathKeep | Tail-shared strings, VROOMM overlays, subtitles for DM voice, Smacker subtitles |
| Hi-res overlay | Arena, Drakkhen, Master of Orion | Draw 12–16 px text over the scaled screen (needed for Japanese; for Polish usually only if the original font is too small to show marks on capitals) |
| LE string relocation | Heroes of M&M 1/2, X-COM UFO / TFTD | Rewrite fixups, place strings after vsize, NOP the uppercasing operation (also what breaks Polish letters) |
| LBX image redraw | Master of Orion 2, Battle at Antares (Godot) | Image frame format, read length limits from the exe, keep glyph codes fixed |
| TSR COM + DAT | Might and Magic 2/3, Ultima V | In-place strings under fixed lengths, fields that show only the first N bytes (class initials) |
| OpenGL proxy | Ultima II | Match 8x8 glyphs and replace them |
| inXile DOSBox | Wasteland | Redraw paragraph images, glyph ring |
| wing32.dll (Win3.x) | Wizardry 7 Gold | Do not translate answer lists |
| ROM under an emulator | Dragon View (SNES) | Patch the ROM in memory, RAM layout table |

## Builds from modified source
| Title | Main techniques |
|---|---|
| fheroes2 | Custom text encoding, glyphs generated on demand, GPL source shipped with the release |
| ScummVM (Xeen) | Modify the engine itself |

## Windows-native games (proxy DLLs and hooks)
| Method / engine | Titles |
|---|---|
| dinput.dll, replaced draw functions | Arcanum |
| wsock32, nine draw functions, HD Mod support | Heroes of M&M 3 |
| Build glyphs in the game's own font format | Heroes of M&M 4 |
| version.dll, replaced font APIs | Divine Divinity, Beyond Divinity |
| dinput8.dll, D3D9, custom text encoding | Dungeon Lords |
| Swap fonts in the font setup function | Demon Stone |
| Find hook sites by pattern search | Dragonshard |
| DWrite.dll | Temple of Elemental Evil |
| dsound.dll, Bink subtitles | Fallout Tactics, Hexplore |
| Display-time template matching | IVAN |
| Wrap/uppercase hooks, translation kept in external user-editable files | Darkest Hour |
| SDL_ttf, PhysicsFS | Dungeons of Dredmor |
| BlitzMax, XOR image diffs | Eschalon Book I/II |
| Comparison with the drawn log | Geneforge, Avernum |
| PUA labels | Grimoire |
| Relocating the exe string pool | X-COM Apocalypse |
| Sprite fonts | X-COM Interceptor |
| Unreal Engine 1 | X-COM Enforcer |
| Atlases, movie subtitles, SteamStub | SpellForce 1/2 |
| RTTI vtables, DirectShow subtitles | Divinity II |
| Bink IAT subtitles, GL | Knights of the Old Republic 1/2 |

## Newer engines
| Engine | Titles |
|---|---|
| Infinity Engine EE (no DLL, WeiDU) | Baldur's Gate EE / SoD / EET, BG2EE, Icewind Dale EE |
| Eclipse (override folder, TLK) | Dragon Age: Origins |
| Unreal Engine 3 (Localization folder) | Might & Magic Heroes VII |
| Custom archives, Scaleform | Might & Magic Heroes VI |
| pak priority | Heroes of M&M V |
| Unity IL2CPP | Wasteland 3 |
| Unity | Wasteland 2 |
| Unity Mono + C# DLL | Fallout Shelter |
| Telltale | Back to the Future |
| Electron | Emerald Woods |
| Virtools (GDI drawing; subtitles wrap only at spaces) | Syberia |
| Virtools (the font only breaks on the two-character literal "\n"; images live in .syb files, hook VxBigFile::Find) | Syberia II |
| Unity Mono (version.dll + embedded C# DLL; old TMP font assets replaced wholesale) | Syberia 3 |
| Unity 2022 Mono x64 (version.dll + embedded C# DLL, Harmony shipped with the game; display-time template translation; generated history text is translated by extracting sentence skeletons and parts from the code into a DF-style template table, lazily loaded with an anchor-word index; hook targets found by name and argument shape, and IL member-reference comparison lets one DLL support several game versions) | Caves of Qud |
| id Tech 3 | Return to Castle Wolfenstein, RealRTCW |
| LEGO TT (ft2 fonts, DAT) | LEGO games |
| Online games (watch the EULA) | Elite Dangerous |
| SteamStub, in-memory tables | Mystara HD |
