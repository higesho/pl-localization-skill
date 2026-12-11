# Test harness

## Principles
- **Test features go into the test build only.** Guard them with `#ifdef <PREFIX>_TEST` and have `build.bat test` output to `build\test\`.
- **What the test build contains.**
  - A unique window title of the form "<PREFIX>-TEST <pid>". One way is to hook SDL_WM_SetCaption.
  - An input channel: commands arrive through shared memory (TESTIO) or a cmd.txt file.
  - Screen dumps.
  - A drawn-text log.
  - Switches driven by environment variables.
- **The harness itself.** `tools/win.py` with start [gog] / shot / click / fclick / key / stop / glshot. `dosbox_ctl.py`, `game.py` and `tio.py` are harnesses with the same role.
- **Never get in the way of the person at the desk.** No bringing windows to the front, no SetForegroundWindow, no moving the real mouse, no going fullscreen. Only touch windows that belong to your own PID. Another session may be running DOSBox or other games on the same desktop.

## Injecting input (methods that work without focus)
- **DOSBox / SDL**
  - Send events with SDL_PushEvent from testio.c inside the test DLL. They arrive even while the window is minimized.
  - Set env `SDL_VIDEODRIVER=windib`.
  - Write the BIOS keyboard buffer at 40:1A/1C/1E with WriteProcessMemory.
  - Send numpad keys as VK_NUMPAD plus scan code.
  - Put windowed and autolock=false in test.conf. Without autolock=false the first click is swallowed.
- **DirectInput**
  - Inject buffered data and SetEvent per device (Dragonshard).
  - If the Steam overlay wraps DI, patch its vtable as well (Elite Dangerous).
- **Hooking GetAsyncKeyState / GetKeyboardState** (Dungeon Lords, ToEE).
- **Injecting into PeekMessage** (HoMM3). Send hotkeys as WM_CHAR (Arcanum). WM_CHAR is also how to type Polish letters (ą, ł, ż...) into name and answer fields; sending AltGr as Ctrl+Alt key events instead tests the game's hotkey handling, not text input.
- **Virtual cursor**
  - Fake GetCursorPos / SetCursorPos / ClipCursor / ClientToScreen.
  - Send a click as "position, nudge by ±1, click" (SpellForce).
  - Send double clicks as WM_LBUTTONDBLCLK (HoMM4).
- **Newer engines**
  - Raw Input (Rewired): use a magic lParam value.
  - FingerGestures: write a fake input provider (Fallout Shelter).
  - Electron: drive it through CDP (Emerald Woods).
  - Wrap SDL_PollEvent (IVAN).
- **Give the pump a re-entrancy guard.** Without one the game died silently (SpellForce).
- **Mouse corrections and quirks**
  - Coordinate corrections: y×0.97, halve x, scale to the INT33 range.
  - Calibrate relative mice by moving in small steps (slowcal.py).
  - Hold the button down for about 0.35 s. If the first click is ignored, send it twice or use a hotkey.
- **When input does not arrive**
  - Some setups only receive keys when your own DLL is loaded. To compare with the English game, use a DLL with an empty translation table (DQ_EMPTY) or an English-display switch (_EN=1).
  - In some games, world clicks do not work through the harness (Wasteland 2 combat, Wasteland 3). Record those as untested. In Wasteland 3, press key 1 before clicking the world.

## Capturing the screen
- **DOSBox**
  - Save the SDL surface to BMP inside SDL_UpdateRects / SDL_Flip. Saving inside the update avoids torn frames. Do not forget SDL_LockSurface.
  - Locking the SDL surface from a capture thread freezes DOSBox. Force a redraw with SDL_VIDEOEXPOSE instead (Stronghold).
  - PrintWindow can return a white image. With windib it works. For openglnb output use PrintWindow(hwnd,dc,3) (MOO2).
  - Dump OpenGL output through dump.req → out.bin (glshot).
  - Take native-resolution screenshots for pages and readmes with Ctrl+F5.
- **D3D**: hook Present and read the back buffer. This also works during movie playback (Dungeon Lords, SpellForce, LEGO).
- **GL**: hook gdi32full!SwapBuffers and read with glReadPixels. Works even for hidden windows (Eschalon Book II).
- **Other methods**: ffmpeg ddagrab, DXGI duplication, Steam F12.
- **When the release DLL cannot be captured**: check that the process is alive, verify the hooks with ReadProcessMemory, inspect generated caches.
- **Movies**: use a mode that saves movie frames without input (MOVIE / MOVIEDUMP). Dump the subtitle band with and without subtitles and count the matches.

## Logs and automatic comparison (the most effective part)
- **Drawn-text logs**
  - drawn.txt: each translated string as drawn, next to the width of the English original. Log the bytes/code points in hex as well as the text, so a wrong glyph or lost diacritic is visible.
  - overflow.txt: strings that do not fit their box.
  - UNTR|: untranslated strings.
  - miss.txt: English strings not found in the table.
  - `draw@caller`: entries per calling function.
  - Compare all of these with the translation automatically (Geneforge, Eschalon, Fantasy Empires, Dungeon Lords, IVAN).
- **TraceText and fopen logs.** Log the copy-protection answer too, so tests can get past it.
- **Exhaustive checks**
  - Load every map in turn (sweep.py).
  - Walk every menu (check_menus.py).
  - Scan memory for translated strings (relcheck.py).
  - Run every string through a rendering simulation (texttest.py, wrapsim.py) to catch width and wrap problems before playing.
- **No logging in the release build.** In release builds, drive tests with a fixed number of key presses.

### Polish checks on drawn text
Polish needs 18 extra Latin letters (ą ć ę ł ń ó ś ź ż and their capitals), runs longer than English with long words, and builds many sentences from inflected parts. Extend the drawn-log comparison to catch:
- **Lost or garbled diacritics.** Normalize both sides to NFC and compare character by character, not just string by string. Flag:
  - a dropped diacritic (ą drawn as a, ł as l, ż as z) or ź/ż swapped;
  - a replacement glyph (?, a box, a blank, or a stray symbol);
  - mojibake from an encoding mismatch: `Å‚ Ä…` (UTF-8 read as cp1252), `Ĺ‚ Ä…` (UTF-8 read as cp1250), `¹ ¿ ³ œ` (cp1250 read as cp1252), box-drawing characters where letters should be (Mazovia/CP852 read as CP437);
  - letters missing from the game's code page (CP437, CP850 and cp1252 have only ó/Ó).
  - A quick script: count the Polish letters per string in the translation and in the drawn log; any difference is a failure.
- **Overflow and truncation.** overflow.txt catches text wider than its box or button. Also log strings that are drawn shorter than the translation (cut off by a fixed buffer or a first-N-bytes field). Test worst cases: the longest string per box, numbers at their maximum digits, the longest names inserted into templates.
- **Clipped marks.** Ć Ń Ó Ś Ź Ż put marks above the normal cap height; ą ę Ą Ę put the ogonek below the baseline; the stroke of ł must stay visible at small sizes. Capture at native size and zoom into the top and bottom rows of the glyph cell. Check tight spots: single-line labels, buttons, list rows with small line height, and highlighted rows where the selection bar is redrawn over the marks.
- **A glyph test string.** Temporarily put `ZAŻÓŁĆ GĘŚLĄ JAŹŃ zażółć gęślą jaźń` into a text that is easy to reach, once for every font and size (title, menu, dialogue, small status/number font), build, and read it at native size.
- **Uppercasing.** Check all-caps headings and names. toupper in the C locale, or `& 0xDF`, leaves Polish letters lowercase or turns them into a different character (in cp1250 ą/Ą, ł/Ł, ś/Ś, ź/Ź, ż/Ż are not 0x20 apart).
- **Line ends.** Flag drawn lines that end with a one-letter word (a i o u w z), and lines broken at a hyphen.
- **Assembled sentences.** Log templates with their filled-in values and check case, agreement and numeral forms (1, 2, 5, 12, 22 of the same item; a feminine and a masculine-personal name).
- **Typed input.** Type names and answers with Polish letters through the harness (WM_CHAR / SDL text input) and confirm they are accepted, stored and drawn. Also send AltGr as the game sees it (Ctrl+Alt+letter key events) and confirm no hotkey fires.
- **Both player genders.** Run gendered dialogue with a male and a female character.

## Reaching hard-to-reach scenes
- **Write guest memory or saves directly**
  - poke.py: rewrite a script to trigger an NPC scene.
  - dpoke.py: turn a conditional branch into jmp.
  - tp.py: teleport by rewriting coordinates.
  - Patch save bytes to create items or states.
- **Force branches or displayed text with environment variables**: EOBJP_DISPTEST, H2JP_ARTCOND, DVSWAP, `cine N` in test.conf.
- **Temporarily put a long text you want to check into a string at an easy-to-reach spot and build** (MM3).
- **Scripts that follow a fixed route**: to_menu.sh, go_*.py.
- **Shortcuts**: start a map directly, copy a starting save, wizard mode, chapter-summary screens.

## Common traps
- **Pressing Esc on the title screen or main menu quits the game** (EoB3, Krynn, Fallout Tactics, Demon Stone).
- **Sending keys on a key-redefinition screen rewrites the bindings** (DragonStrike).
- **The game pauses, minimizes itself, or stops calling Present when not in front** (KOTOR, LEGO Batman 3, BTTF Ep5). Some games exit with a division by zero in the background (Hexplore).
  - Fix: `SDL_VIDEO_MINIMIZE_ON_FOCUS_LOSS=0`.
- **Another session holds exclusive mode**: device lost. Use a fake DirectDraw (HoMM3, Darkest Hour).
- **Hot-patch d3d9 Reset / Present in the code, not in the vtable.** With the vtable alone the game really went fullscreen and changed the desktop resolution (Dragonshard).
- **The Steam overlay re-hooks Present**: re-patch from a watchdog thread.
- **GOG's ddraw wrapper re-applies its hooks after DllMain**: unwrap it (HoMM4).
- **Compatibility settings for old games**: `__COMPAT_LAYER=DWM8And16BitMitigation` (Divine Divinity).
- **Subtitles off by default**: LEGO, BTTF.
- **First launch only goes fullscreen or shows a language picker**: Wasteland 3, BTTF.
- **A launcher such as Ubisoft Connect is required**: HoMM7.
- **steam_appid.txt must be placed temporarily**: Dragon Age: Origins, LEGO, HoMM7.
- **SteamStub restarts the process**: pass settings through a flag file instead of environment variables (Wasteland).
- **A previous process is still alive and locks the DLL**: check for running processes before each test.
- **Judging click success by image difference gives false positives** (HoMM3).
- **fheroes2 reads HOME first**: under Git Bash, set a test HOME.
- **Windows reserved names**: con.py cannot be used as a file name.
- **.bat files with non-ASCII (Polish) rem lines**: run them from PowerShell with `chcp 65001`.

## Cleanup (every time)
- **Test on a copy (game_test) whenever possible.** Back up existing saves first. Steam Cloud also syncs saves under %LOCALAPPDATA%.
- **Restore what the game wrote**: cfg, ini, registry, My Games, Roaming/Local settings, data such as DEFAULT.PTY. List the targets in cleanup.txt. Do not change the existing resolution settings.
- **Remove what you placed**: test DLLs, steam_appid.txt. Put back any older winmm.dll that was there before. If `win.py stop` deletes the release DLL, restore it after testing.
- **Blur the Steam user name shown on title screens in published images.** Delete captures that contain auth tokens.
- **If the startup log shows many exceptions, also launch without the patch and compare the count.** If it is the same, the patch is not the cause. In Caves of Qud 2.0.213, a different localization mod from the Workshop broke MutationFactory and produced 2370 exceptions.
- **If there are several game versions, check the intro text, dialogue and menus on every one.** A translation added for one version can break another (Caves of Qud: a paragraph translation added for the Diaspora beta turned the first sentence of the 2.0.211 intro back into English).
