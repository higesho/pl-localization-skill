# Injection methods

Titles in parentheses are games where the technique was used in Japanese localization work; the techniques transfer to Polish.

Polish text is longer than the English source (about 10–20% in characters, 25–30% and more in short labels) and its words are long, so wrapped text needs extra lines. Any method that must fit the translation into the original byte count (in-place replacement, fixed-size buffers, fixed-length table entries) will overflow far more often than it did for Japanese, which was usually shorter than English. Prefer methods that let the text grow.

## Order of preference
1. **Override without a DLL** (first choice). Use an override path the game already reads.
   - DA:O's override folder
   - Infinity EE's `lang/<locale>` (e.g. `lang/pl_PL`) and override, WeiDU mods (for EET, add a row to compatibility.tbl)
   - UE3's `Localization\<LANG>` (Polish is `POL` in UE3)
   - HoMM6's numbered Data23.orc (together with msimg32.dll)
   - HoMM5's pak priority
   - Caution: overrides work per file, so missing IDs come out blank. Ship complete files that include the untranslated English entries. A same-name file in the user folder hides the game's file entirely (HoMM7).
2. **File redirection through a proxy DLL**
   - Hook CreateFileA/W (IAT), FindFirstFile, fopen.
   - Make the game read rebuilt, translated files from `%TEMP%` or `%LOCALAPPDATA%\<abbr>_PL`.
   - Include size and mtime in the cache key.
   - Use a different cache folder name per title. When UFO and TFTD shared one name, each deleted the other's cache.
3. **Replacement at load time**
   - Target loader functions: the mes loader (Arcanum), table loading (HoMM4 identifies each table by an FNV hash of its first 2 lines), memcpy (SpellForce), ReadString (HoMM3), GetString (Hexplore).
4. **Replacement at draw time**
   - Replace the font/draw functions and look up the translation by `FNV(English text)`. The DLL does not need to carry the English text.
   - If the lookup fails, try in order: %s/%d patterns -> splitting into known fragments -> `{0}` template matching (IVAN, Dredmor combat messages).
   - Also translate the %s arguments of composed strings. Tell callers apart by return address (write per-caller translations in context.json). Polish needs this far more than English did: the inserted noun must take the case the sentence needs ("Znalazłeś miecz / tarczę", "Brak miecza / tarczy"), and verbs and adjectives agree with its gender and number ("zginął / zginęła"), so a single template often needs per-argument variants and case forms.
   - Because draw-time replacement happens after the game has measured the string, the wrap and fit functions must also be hooked (see investigation.md), or the longer text runs past its box.

## Choosing the proxy DLL
- **Pick a DLL the exe or one of its dependencies imports.** Candidates: winmm, version, dinput8, dinput, dsound, wsock32, msimg32, DWrite, wing32, opengl32.
- **Do not use a DLL that a compatibility shim loads from System32 first.** AcGenral/apphelp preloads version.dll (HoMM3 switched to wsock32, W3 to winmm).
- **For DOSBox games, put winmm.dll in the DOSBox folder.**
- **Generate exports from the real DLL and forward all of them.**
  - Use `gen_proxy.py`. winmm has 192 (194) exports, version has 17.
  - Build forwarders with `#pragma comment(linker,"/export:...")`.
  - Before release, LoadLibrary e.g. dinput.dll with the proxy already loaded. When only 83 exports were forwarded, dinput.dll could not find mmioCreateChunk and users got an error.
- **Do not load XInput and the like in DllMain; load them lazily.**
- **Use MinHook for hooks.** Embed data as RCDATA (LZ4/LZNT1) or keep it in an external file.

## DOSBox games
- **Embed the callback instruction `FE 38 nn` into game code and handle it in C.**
  - Check the original bytes before writing. Avoid positions that overlap a relocation word (`mz.py check`) and addresses that are jump targets.
  - Do not place it in an exit (pop/ret) shared by several functions. Instead, rewrite the return address to a trampoline at the entry (Ravenloft).
  - DOS4GW checks for "WATCOM" right after the entry jmp, so do not rewrite that jmp (HoMM2).
  - When emulating a push, use ES = PHYS_ES>>4. Reading Segs.val gave 0 (DragonStrike).
  - When returning from a hook, preserve the game's assumptions (B=0 etc.) (Dragon View).
- **Three ways to apply patches.**
  1. Return a patched copy at fopen.
  2. Intercept INT21 3D/3F/42/3E and serve a virtual file (Drakkhen).
  3. For a compressed exe, search conventional memory and patch on every fopen.
- **Read files with your own CRT.** Mixing msvcrt FILE* crashed DOSBox (HoMM2).
- **The DOSBox conf can also be swapped for a private copy through the fopen hook.** Useful for scaler settings and similar (MOO1, Wasteland).
- **Emulator tricks.** A SNES ROM can be patched in memory (Dragon View). A GL proxy can match drawn 8x8 glyphs and replace them, a form of draw-time replacement that needs no game-code hooks (Ultima II).

## Where to put strings inside the exe
For Polish, relocation is the normal path and in-place replacement is the exception. Plan for relocation from the start and keep in-place only for strings whose translation genuinely fits.
- **In place.** There is a hard byte limit: the original length including its terminator. Only use it when the translation fits without cramming; abbreviating labels to force a fit (e.g. "Atq." for "Ataque") is acceptable for tight UI labels, but not for prose.
- **Relocate to free space and rewrite every reference (fixups, push imm, `mov ax,imm; jmp`, far pointer pairs).**
  - Free-space candidates: unused error-message areas (Al-Qadim's EXE_RETARGET), a 4 KB block carved from a free DOS MCB (tagged e.g. "HFPT"), scratch space right after the font, past the vsize of an LE object.
  - Placing it before vsize overwrites the stack or BSS (HoMM1 froze on the loading screen).
  - With Polish the pool fills quickly. Measure the total translated size early, and if one free area is not enough, combine several or allocate a new block.
  - If there is no free space, overwrite in place and restore on the next call (DQK).
- **Watch out for tail sharing and mid-string references.**
  - Tail-sharing examples: "MALE" = "FEMALE"+2, Black Knight -> Knight, alignment letters at the end of class names, the fopen mode "r" shared with the end of a string.
  - Mid-string reference example: '@R@Digging…'
  - Relocate these with individual keys (MM3's `P.<slot>`). Keep a script that checks whether several tables point into the same string (`mm3_slots.py`).
  - Tail sharing breaks in Polish, where one word is rarely the tail of the other (e.g. "MĘŻCZYZNA" / "KOBIETA"); every shared string must be split and relocated.
- **Rewrite every entry of a fixed-length table in place.** Moving only the first pointer makes the remaining entries read other memory (Avernum). If the entry width is too small for Polish, rebuild the table elsewhere and repoint all its users, not just the first.
- **Zero-padding an in-place translation breaks records that are walked sequentially.** Do not put extra zeros after strings that are not the last one (HotL).
- **Replace literals only at sites whose instruction type is on a whitelist** (Eschalon 2).
- **Enlarge buffers or preserve sizes.**
  - Enlarge the malloc size of decode buffers (Al-Qadim 0x12c -> 0x800). Expect to do this often: check every buffer, name field and line buffer the translated text passes through against the longest Polish string.
  - Pad where the original size must be kept (intros, GFF frames).
  - Fixed-width record fields (character names, item names saved to disk) usually cannot grow without breaking saves; keep translations within the field or translate only at display time.

## Rebuilding resources and images
- **Text baked into images.** If the format can be decoded and you can draw with a free font, redraw it. Polish labels may not fit the original button or banner; shrink the font, abbreviate, or widen the image if the format and layout allow. If the format cannot be decoded, leave it in English and say so on the page.
- **Always keep trailing data after the palette (click masks etc.).** Dropping it broke world-map clicks (Arena).
- **Frame 1 of a button is often a full image, not a delta.** Re-encode in the original format. If you change the size, fix w,h in the header too (MOO2's LBX).
- **Do not replace a file whose new data does not fit its original size.** Point the DAT entry table to a virtual area past EOF instead (LEGO LOTR).
- **Hook the listing function and inject a virtual file.** Name it zz~pl.pk3 so it wins on sort order (RTCW).
- **Inventory every entry to avoid untranslated images** (MOO2's LBX).
- **After building an atlas, decode the output and compare it with the original.** New glyphs had spilled into the original glyph area (LEGO LOTR). Also check the texture size limit (LEGO SW was fixed at 2 MB and was patched to 16 MB). Adding the 18 Polish letters is far fewer glyphs than a CJK set, so an atlas usually fits; see encoding-fonts.md.

## Engine-specific runtime hooks
- **Mono**: load a C# DLL on the first mono_runtime_invoke and detour JIT-compiled methods from C# (Fallout Shelter).
- **IL2CPP**: hook BuildLookup after il2cpp_init. Without gc_disable and the write barrier it crashes (W3).
- **Electron**: swap package.json from version.dll so the app loads your own main, and serve files through protocol.interceptFileProtocol (Emerald Woods).
- **UE1**: redirect the .int files. Wrap GlobalSetProperty and the string constants in GNatives (Enforcer).
- **UE3**: hook GetCommandLineW and append `-LANGUAGE=<LANG>` (e.g. `-LANGUAGE=POL`) (HoMM7).
- **NOP out language-check branches by byte pattern** (HoMM6's 0x409 skip).
- **When rewriting tables in memory, write them before the objects are constructed** (Mystara).
- **PhysicsFS-based games ignore CreateFile hooks.** Hook XML_Parse and PHYSFS_mount (Dredmor).
- **id Tech 3 x64**: hook SDL_LoadFunction (RealRTCW).

## Version-tolerant injection (Harmony / C#)
- **Find injection targets by search.** Do not hard-code them by parameter-type order (Caves of Qud's Hooks.cs).
  - Look up types by full name; if not found, search the game assemblies by simple name. This survives namespace moves. If a method is missing, also search nested types (Origin.Loader etc.).
  - Collect methods by candidate names. Derive what the target must provide from the patch method's parameters (names, positional `__0` etc., types, ref, `__instance`, `__result`) and apply only to candidates that match.
  - Receive patch parameters by position `__0`, not by name, and with a common base type (`IReadOnlyList<string>`, `object`). One patch accepted both `string[]`/`List<string>` in game version 2.0.211 and `IReadOnlyList<string>` in 2.0.213.
  - At startup, log which patch hit which function and which were not found. Patches for types that exist only in some versions are tried only when the type exists.
- **Verify that one DLL works across several versions.** Copy each version's Managed folder to ref/<version> and compile against each. From `ilspycmd --ilcode` output, keep only member-reference lines (call/callvirt/newobj/ldfld …) and compare them (tools/compat_check.py). If they match, the DLL calls the same functions on both versions. Replace any differences with reflection (Compat.cs).
- **Names can collide with the game's extension methods.** `string[].Contains` resolved to a ZString extension when compiled against a newer version and failed to compile. Use `Array.IndexOf`.
- **If there is an official translation entry point, feed translations there.** CoQ 2.0.213's `XRL.Language.Strings.TryGetString(Context, ID, out Result)` puts the ID (the English template) into Result and returns false on a miss. A postfix looks up the translation table, replaces Result and sets `__result = true`. Conversations only use the result when it is true. Do not use partial (per-fragment) translation here: the fragment "There" leaked into an intro text.
  - Learn which attributes to translate (tags, parts, attributes) from the official example files (the ▶ markers in ExampleLanguage/*.example.xml), then apply the rules to all data for extraction. Pick up what the examples do not cover separately (in CoQ, the Origins intro text <p>).

## Movie subtitles
- **Hook targets.**
  - Bink: hook BinkOpen, BinkCopyToBuffer, BinkClose through the IAT (FoT, SpellForce, KOTOR, TFTD).
  - Smacker: SmackToBuffer, SmackDoFrame (HoMM3, DeathKeep).
  - DirectShow/WMV: find the vtable via RTTI and draw in DoRenderSample (Divinity II).
  - Voice-triggered: hook the playback function by name hash (RTCW, the DM voice in Fantasy Empires).
- **Restore the subtitle band's pixels from a saved copy before drawing each frame.** This copes with delta decoding and double-buffered designs. Measure whether the game copies the previous frame before designing this (DeathKeep).
- **Identify movies by name, or by width, height and frame count.** When the movie is stretched to full screen, correct for the scale ratio (SpellForce).
- **For burned-in subtitles, blank the band and draw over it.** Detect them with movie_cards.py (KOTOR).
- **The GL context or textures may be recreated before or after a movie.** Use a deliberate loss test (KJP_SIMLOSS) to check the rebuild path.
- **Subtitles were disabled under HD Mod.** Hooking froze the logo video (HoMM3).
- **First find out which videos actually have speech** (HoMM3: 2 of about 240).
- Polish subtitle lines are longer and read more slowly; allow two lines per cue and split long cues by time rather than shrinking the font.
- For the transcription workflow, see translation.md.
