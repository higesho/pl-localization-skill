# Polish as the source language

Notes for translating a game **from Polish** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Polish text is mostly ASCII.** Search for plain words first (Zapisz, Wczytaj, Nowa gra, Opcje, Wyjdź, Kontynuuj), then look at the bytes of the Polish letters around the hit to identify the encoding.
- **Encodings to try, by era:**
  - DOS: Mazovia (the de facto Polish standard from the late 1980s, several variants) or CP852 (Latin-2) (MAZ, CP). Many other in-house encodings existed (KPZ); some games simply wrote without diacritics or used their own font codes.
  - Amiga: AmigaPL or xJP (KPZ). Windows: cp1250. Unix and old web: ISO 8859-2. Modern engines: UTF-8 or UTF-16LE.
- **Byte patterns** (CP):

| Word | cp1250 | ISO 8859-2 | CP852 | Mazovia | UTF-8 | UTF-16LE |
|---|---|---|---|---|---|---|
| grę | 67 72 EA | 67 72 EA | 67 72 A9 | 67 72 91 | 67 72 C4 99 | 67 00 72 00 19 01 |
| Wyjście | …6A 9C 63… | …6A B6 63… | …6A 98 63… | …6A 9E 63… | …6A C5 9B 63… | …6A 00 5B 01… |
| Łuk | A3 75 6B | A3 75 6B | 9D 75 6B | 9C 75 6B | C5 81 75 6B | 41 01 75 00 |
| żółw | BF F3 B3 77 | BF F3 B3 77 | BE A2 88 77 | A7 A2 92 77 | C5 BC C3 B3 C5 82 77 | 7C 01 F3 00 42 01 |

- **Telling them apart:** the same byte means different letters (A5 is Ą in cp1250, ą in CP852, Ń in Mazovia). Count high bytes: ę, ą, ó, ł, ż, ś are the most frequent Polish letters, so the most frequent high byte is usually one of them.
- **Names and nouns are inflected in the text.** A search for "Geralt" misses "Geralta", "Geraltowi", "Geraltem"; search by stem and lemmatize before building a glossary (GRAM).
- **Market and engines:** Poland had its own DOS-era productions, some released only in Polish (Tajemnica Statuetki, Metropolis, 1993: WPTS). Modern Polish studios mostly ship English text alongside Polish in the same tables; check for an official English text before translating from Polish at all, and compare both when they exist.
- **Fonts in the original:** Latin bitmap or vector fonts with the 18 Polish letters added, often limited to the cp1250 repertoire. cp1250 covers German fully but lacks à è ê ì ò ù œ (French/Italian), ñ ¿ ¡ (Spanish), ã õ (Portuguese), ğ ı İ (Turkish) (CP, checked here). Cyrillic, Greek and CJK targets need a new font, not a remap.
- **No-break spaces are data.** Polish strings may carry U+00A0 after one-letter words (w, z, i, a, o, u) and in "20 000" (MS, PWN-P). Convert or strip them where the target font or wrap does not expect them.

## What Polish does not mark (the translator must decide)
- **Definiteness:** Polish has no articles. "Weź miecz" is "take the sword" or "take a sword"; targets with articles (en, de, fr, es, it, pt) must choose.
- **The subject:** pronouns are dropped and the verb carries person; in the present and future tense it carries no gender. "Idzie" is he, she or it goes; recover the subject from context.
- **Tense detail:** three tenses plus aspect. English perfect and progressive, and Romance imperfect/preterite choices, come from aspect and context, not from a tense form.
- **Which "you" in some forms:** Pan/Pani lines are grammatically third person ("Czy Pan chce…?" = "Do you want…?").

## What Polish marks that targets may lose
- **Speaker and addressee gender:** past tense and adjectives show it ("byłam gotowa" = a woman speaking; "Znalazłeś" = said to a man) (GRAM). English loses it; Japanese may need it in speech style; targets with agreement keep it. Build the character sheet from these forms.
- **Formality and its gender:** ty, Pan (man), Pani (woman), Państwo (group). English loses all of it; render through titles, names and word choice; record the mapping for targets with T/V or speech levels.
- **Group composition:** past-tense plural "byli" / "oni" means the group includes a man; "były" / "one" that it does not (GRAM).
- **Aspect:** perfective vs imperfective (zrobił / robił) separates done from in progress or repeated.
- **Grammatical gender of things:** śmierć (death) is feminine, so personified Death speaks with feminine forms; the target may need another gender or none.
- **Diminutives and vocatives:** Kasia, Kasieńka for Katarzyna; "Panie!", "Geralcie!" signal affection, mockery or respect.

## Layout assumptions that break
- Space-separated Latin text in Latin fonts. CJK targets need wrapping without spaces, larger cells and many more glyphs; Thai needs dictionary breaking.
- Polish runs longer than English (see polish-notes.md in the skill), so English usually fits; German and Russian may not; CJK is shorter in characters but wider per glyph.
- Field limits counted in cp1250 bytes break when targets need 2–3 UTF-8 bytes per character.
- Case-form tables (nominative, genitive… of each item) and templates that pick a case have no counterpart in targets that need articles or particles instead; plan a new slot design rather than filling the Polish columns.
- Hotkeys taken from Polish words; reassign for each target.

## Style features that need equivalents
- **Registers:** ty vs Pan/Pani; courtly Wasza Wysokość; old gentry speech (waść: WIKT) in historical fantasy. Map each to a target register consistently per character.
- **Dialects and regional speech** (Podhale highlanders, Silesian) and Slavic folklore creatures (strzyga, utopiec, leszy): keep the names, explain through context, or pick established target terms.
- **Profanity** is frequent in adult Polish dialogue and graded in strength; translate at the same strength (NF).
- **Onomatopoeia and wordplay:** bum, trach, ała; puns built on case endings rarely survive.
- **Names:** Polish names keep their diacritics in Polish text; English text often strips them (Łódź → Lodz); decide per title. Transliterate from pronunciation, not spelling: ł sounds like English w, sz cz rz/ż are single sounds, so a spelling-based katakana or Cyrillic rendering of "Łukasz" goes wrong.

## Common LLM/MT misreadings of Polish
- **False friends in reverse:** aktualnie → "actually" (means currently), ewentualnie → "eventually" (means possibly), pensja → "pension" (salary), lunatyk → "lunatic" (sleepwalker) (HLT).
- **Pan/Pani read as "Mr"/"Mrs" in the third person** instead of "you".
- **Wrong subject** after a dropped pronoun, or gender guessed from the English default.
- **Double negation read as positive:** "Nikt nic nie widział" = "Nobody saw anything".
- **Free word order:** "Psa ugryzł kot" = the cat bit the dog; the case endings, not the position, mark the subject.
- **Particles:** "no" ("well", "come on"), "chyba" (probably / I guess; "chyba że" = unless), "już" / "jeszcze" (already / still, yet).
- **Imperfective past rendered as completed** ("czytał" = was reading, used to read).
- **Inflected names copied into the target** ("Geralta" instead of "Geralt"), and diminutives taken for different characters.

## Sources
- CP: Unicode mapping tables CP852, CP1250, ISO 8859-2 — https://www.unicode.org/Public/MAPPINGS/
- MAZ: Wikipedia, Mazovia encoding — https://en.wikipedia.org/wiki/Mazovia_encoding
- KPZ: Wikipedia (pl), Kodowanie polskich znaków — https://pl.wikipedia.org/wiki/Kodowanie_polskich_znaków
- GRAM: Wikipedia, Polish grammar — https://en.wikipedia.org/wiki/Polish_grammar
- WPTS: Wikipedia, Tajemnica Statuetki — https://en.wikipedia.org/wiki/Tajemnica_Statuetki
- MS: Microsoft Polish Localization Style Guide — https://aka.ms/polish-styleguide
- PWN-P: PWN Poradnia on one-letter words at line end — https://sjp.pwn.pl/poradnia/haslo/sieroty-na-koncu-wiersza;18684.html
- NF: Netflix Polish Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/216787928-Polish-Timed-Text-Style-Guide
- HLT: M. Zamorski, "Surrounded by false friends" — https://old.hltmag.co.uk/may05/sart04.htm
- WIKT: Wikisłownik, waść — https://pl.wiktionary.org/wiki/waść
