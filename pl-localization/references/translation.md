# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Polish. Sources for Polish facts: [polish-notes.md](polish-notes.md).

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width/bytes, case/gender tags)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, length, untranslated, diacritics, numeral/gender lint; re-translate failures
merge.py         priority fixes.json (English key) > fixes_auto > out/; normalizes
postfix.py       postfix.tsv (term unification; * and regex allowed; inflected forms listed)
make_patch.py    patch blob, data files, TLK
make_font.py     collect every character used (ą ć ę ł ń ó ś ź ż, capitals, „ ” – —) and check glyph coverage
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```

## Style decisions before translating
- **One standard Polish**, no regional variants to choose. Decide instead, in the style sheet:
  - spelling edition: the RJP rules in force since 1 Jan 2026 or the earlier ones (small differences);
  - stat abbreviations: PŻ (punkty życia, common in games) or PW (punkty wytrzymałości, Polish D&D), PD for experience, KP for armour class; or English HP/XP if the game shows them as symbols;
  - whether Ty/Twój toward the player is capitalized (courtesy capital, optional: PlayStation and Microsoft do, Steam does not mid-sentence);
  - quote marks „ ” or straight quotes; dialogue dash in prose.
- **Sentence case for UI labels:** "Nowa gra", "Wczytaj grę", "Wyjdź z gry". English Title Case ("Nowa Gra") looks translated.

## Register
- **Forms:** ty (2nd singular, the default toward the player in games and platform UI: "Możesz…", Minecraft's "Nie żyjesz!"); Pan / Pani with 3rd-person verbs (formal; gendered: "Czego Pan sobie życzy?" / "Czego Pani…"); Państwo (formal plural); wy (plural "you"). Courtly and archaic: Wasza Wysokość, Wasza Królewska Mość, "Panie!" to a lord, waść (old gentry speech; only with evidence in the source's tone).
- **Decide per character in the character sheet:** how they address the player (ty, or Pan/Pani from servants, guards or townsfolk toward a noble or stranger), own formality, quirks.
- **Pan/Pani is gendered.** An NPC who says "Pan" to a male hero says "Pani" to a female one, and the verbs follow ("Pan przybył" / "Pani przybyła"). It needs a per-gender string like every other player-gender line.
- **UI text:** imperative 2nd singular for buttons and instructions (Zapisz, Usuń, Wybierz klasę); verbal nouns for progress (Zapisywanie…); impersonal -no/-to past for system reports (Zapisano grę, as in Minecraft), ordinary Polish for "has been done".
- **An NPC addresses the player the same way in every line** unless the story changes it. Switching ty ↔ Pan means switching every verb and pronoun (masz / ma Pan, twój / Pana).
- Drop pronouns Polish does not need ("Widzisz to?", not "Czy ty widzisz to?"); swój for the subject's own.

## Runtime-assembled text
Polish nouns take 7 cases and 3 genders (masculine: personal, animate, inanimate); past-tense verbs and adjectives agree with the subject. English templates break in every slot.
- **Case of the inserted noun:** "You found %s" → Znalazłeś %s needs the accusative (miecz, tarczę, linę); "No %s" → Brak %s the genitive (miecza, tarczy); "with %s" → z %s the instrumental (mieczem); "in %s" → w %s the locative (w Krakowie, w jaskini). A nominative table entry is wrong there for most nouns.
- **Agreement with the inserted subject:** "%s died" → %s zginął / zginęła / zginęło / zginęli / zginęły; "%s is broken" → zepsuty / zepsuta / zepsute.
- **Numerals:** CLDR one / few / many: 1 moneta, 2–4 monety, 5–21 monet, 22–24 monety, 12–14 monet; fractions 1,5 monety. With 5+ the verb is neuter singular ("Zginęło 5 goblinów"). Masculine-personal nouns usually take the genitive ("dwóch strażników"). Use plural keys if the engine has them; else "Monety: %d".
- **Names decline:** Raistlin → Raistlina, Raistlinowi, z Raistlinem; Geralt → Geralta. English possessive 's becomes a following genitive: Raistlin's Staff → Laska Raistlina. Name and item tables need case columns.
- **Strategies, best first:**
  1. Whole-sentence keys per case/gender (ICU `select` on gender outermost, `plural` inside, complete sentences in every branch).
  2. Case-tagged tables: each name or item stores gender (m1 personal / m2 animate / m3 inanimate / f / n, plural) and its forms (nom, gen, dat, acc, ins, loc, voc). Templates name the case they need (`{item:acc}`, `{name:gen}`) and agreement endings (`{zginął|zginęła|zginęło}`), resolved at draw time by a hook.
  3. When the engine allows nothing else, the Polish system-text devices: a head noun that carries the case and gender ("Gracz %s dołączył do gry", "Otrzymano przedmiot: %s") or a colon before the slot ("zabity przez: %s"), both used by Minecraft. Keep these for logs and system lines; dialogue gets real sentences.
- **Player gender:** Znalazłeś / Znalazłaś, Jesteś gotowy / gotowa, Byłeś / Byłaś, Pan / Pani. Keep a masculine and a feminine string per gender token (like dialog/dialogF in BG/EE). If the engine has no token, add one in the patch: read the player's sex from the game state and pick the string at draw time. The bracket form "Znalazłeś(-aś)" (Steam, Microsoft) is a fallback for system text only, never for spoken lines. Use the gender the original gives each character.
- **Word order:** adjective before the noun in ordinary phrases (długi miecz), after it in fixed terms if the glossary says so; name+noun concatenation must be reordered.

## Before translating
- **Glossary and style sheet** fixing each speaker's register (SpellForce 2); glossary rows carry gender and case forms.
- **Proper nouns and context-heavy texts with a stronger model (Sonnet class), body with the light model** (fheroes2).
- **Reuse existing translations.**
  - Sister titles by exact English match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, FiD from SF2 21,093).
  - Official Polish releases (long tradition of full localizations, e.g. CD Projekt's Baldur's Gate) and Polish tabletop editions for setting terms (Dungeon Lords). D&D: TM-Semic (AD&D 2e), ISA (3e–4e) and Rebel (5e) differ; pick one per series glossary, never mix.
  - Community translations ("spolszczenia"), fan wikis (FoT, Elite), translation mods (DA:O, Darkest Hour): **check the license and ask the authors; do not copy without permission.** If the English changed, take a line only when its % formats match.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary (classes, races, alignments, skills) for every title.
- **Length.**
  - Give the translator each string's max width or bytes (Polish letters: 1 byte in cp1250/Mazovia, 2 in UTF-8). Short labels grow most.
  - Read loader limits from the exe (MOO2: over-long text aborts). Enforce fixed fields in merge (Dungeon Lords 21/31 bytes); overflow corrupts stats or crashes (Dungeon Hack).
  - Abbreviation glossary used everywhere (PŻ/PD/KP or the D&D set PW/PD/KP/ST).
  - Too-tight limits make the model butcher terms; re-expand by regex (Stronghold). What cannot fit stays English, listed (UA).
- **Microsoft's house style** (check against games published in Poland first): "Nie można…" for Cannot/Failed to, "Niestety" instead of apologies, errors end with a period, lower case after a colon. Its gender-neutral rewording is not adopted (see Player gender).
- **Hotkeys:** reassign from the translated label's letters (Wyjdź → W, Opcje → O), unique per menu, never Polish letters (ą ł ż are not single keys: they need AltGr), mark the key in the label. Hard-coded keys are shown: "[Q] Wyjdź".

## After translating: bilingual review
**After the format checks, always check meaning against the source**; sheet and glossary first, body after. See [review.md](review.md).
- Build the character sheet before translating, from introductions, pronouns and lines.
- Decide short terms from kind, definition and usage (general-goods Plate = talerz, not zbroja płytowa).

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay English; translate only at draw time.**
- **Detection:** intersect strings in scripts/data with exe constants; for each hit, check the exe: push offset then strcmp/strncmp means a keyword. List them in the builder's NEVER list (keep_en.json).
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (translated, conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name (same padding as the compare source); BTTF LED dates, `[empty]`, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); name tables that build sprite file names (HoMM1: keep an English copy, repoint); literals merged with config keys (BaA), save names, input fields.
- **Save-folder and profile names stay English** (BG2EE: "disk full" on one reporter's PC). Folder names with Polish letters add path bugs.
- **Translated labels compared with English: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N letters** for compares or file names: keep a Polish→English map (LoL voice files, Ultima V JOIN).
- **Words used as exe literals and in file I/O:** handle each use separately (Eschalon EMPTY).
- **Typed answers and passwords:** if the patch can hook the compare, accept English and Polish, case- and diacritic-insensitive (zolw = żółw). Otherwise show the keyword: "burmistrz (MAYOR)" plus "type the answer in English".
- **Riddles:** never print the answer. Check needed numbers and names survived (MM3). Multiple choice: the answer, decoys, "type it yourself" (Bard's Tale). Manual-lookup copy protection is the opposite: showing the answer is fine.

## LLM pitfalls and post-processing
- **Deduplicated short strings lose context:** E/N/S/W (in Polish, W reads as wschód = east; use Pn/Pd/Wsch/Zach or keep N/S/E/W as symbols), Space (kosmos vs Spacja), Save → "Zapisz" vs "Ocal" (rescue), Open → "Otwarte" (shop sign) vs "Otwórz", "OK" → "Normalny". Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker, per-register and per-gender variants** (Geneforge). A line shared by several speakers must fit each of them; split it per speaker where the engine allows (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade). Polish postfix rules must list inflected forms, or they miss "miecza", "mieczem".
- **Names:** diacritics added or dropped; names that should stay get translated (Stone, Hawk). Restore % format case (HoMM4).
- **Lyrics may be refused**; translate by hand (DA:O). Reject fixes that drop English brand names (Elite). No quotation marks the English lacks (SpellForce).
- **"it"** → on/ona/ono by the Polish noun (miecz → on, tarcza → ona), not by English.
- **Polish-specific:**
  - False friends: actually ≠ aktualnie (właściwie), eventually ≠ ewentualnie (w końcu), pension ≠ pensja (emerytura), lunatic ≠ lunatyk (szaleniec), data ≠ data, novel ≠ nowela (powieść).
  - Calques ("robić sens", "na końcu dnia", "być w stanie" for every "can"); passive "został zrobiony przez" where Polish uses an active verb or -no/-to.
  - English punctuation: Polish needs a comma before że, który, gdy, aby, bo…, and none before i/oraz; English Title Case in labels.
  - Wrong aspect: "Zapisuj" (keep saving) for Save.
  - Wrong numeral agreement ("5 monety", "2 monet"); masculine forms for female characters; ty and Pan mixed within one speaker; "Pan masz" (Pan with 2nd-person verb).
  - Drift into Czech, Slovak or Russian forms (ž, č, š, ř, "je" for "jest", Cyrillic lookalikes).
  - Missing diacritics (zolw, zrodlo) usually mean an ASCII fallback in the pipeline; fix the encoding step.
- **False "keep English" detection** ("Ghost Planet 1.1" taken as a file name, HoMM2). Empty pieces of split texts marked "-" (Gold Box).

## Check scripts
- **check_all.py:** MISSING / TOKENS / NODIACRITIC / MOJIBAKE / NO_GLYPH (SpellForce 2).
- **Lints** (lists in [review.md](review.md)); name_scan.py, glosscheck.py for spelling variants and inflected forms; scan_gap.py, cache_scan.py for English left; texttest.py for overflow (every string through width, wrap, draw).
- **qa_text.py:** conditional prompts, quantity fragments, color spans (Eschalon). *_slots.py: shared pointers.

## Voice and movie transcription
- faster-whisper with word timestamps; re-run some videos with VAD off.
- movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies.txt → movie_build.py → gen_moviesub.py (FoT, SpellForce, KOTOR, DeathKeep).
- Subtitle norms (Netflix Polish, details in polish-notes.md): 2 lines of 42 characters, 17 cps for adults; never split adjective/noun, name/surname, nie/verb, preposition/noun; "- " for two speakers; one … character; numbers 1–10 in words; profanity at the original strength.

## Review builds (for helpers)
- F12 toggles English/Polish and shows bilingual-table IDs (MOO2, BaA). ID tags in short fixed fields crashed; test save/load.
- Review code inside `#review{ }` markers, stripped at release (pkg.py); rebuild the normal version afterwards.

## Post-release fixes
- `fixes.json` (English key, highest priority). If re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7).
- Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "English left?"** `$day`, `=name=`, `*x*` counted as English and good templates were discarded (CoQ).
- **Reorder "A, B and C" → "A, B i C" only when every item is translated** (no comma before i). Passing capitalized words as names turned "Save and Quit" into "Save, Quit".
