# Polish reference notes (sourced)

Facts the other files rely on, with their sources. Where sources disagree, both are given; pick one per title and record it in the style sheet. Items marked *unverified* are common knowledge that no source checked here states.

**Policy: follow the target culture.** Write the Polish a Polish player expects: grammatical gender, the speaker's own forms, the address forms of the setting. Vendor inclusive-language guidance (rewording to hide gender) is not adopted as a default; characters keep the gender the original gives them, and player-gender lines get one string per gender.

**Corporate style guides are not the culture.** MS and NF describe Microsoft's and Netflix's house styles. Real usage can differ: Microsoft asks for gender-neutral rewording and always-capitalized Ty/Twój, while Steam writes "twój" in lower case mid-sentence and games address the player as ty. The default is what Polish speakers actually read: games and platforms published in Poland, books, player communities, RJP and PWN rules. Corporate rules are labelled as such.

## Sources
| Short | Source |
|---|---|
| MS | Microsoft Polish Localization Style Guide — https://aka.ms/polish-styleguide |
| NF | Netflix Polish Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/216787928-Polish-Timed-Text-Style-Guide |
| RJP | Rada Języka Polskiego, Zasady pisowni i interpunkcji polskiej (rules in force from 1 Jan 2026) — https://rjp.pan.pl/app/uploads/2026/02/2_zalacznik-do-komunikatu-Zasady-pisowni-07-10-2024.pdf |
| PWN-Z | PWN spelling rules [196], division at a hyphen — https://sjp.pwn.pl/zasady/Podzial-wyrazu-w-miejscu-lacznika;629553.html |
| PWN-P | PWN Poradnia on one-letter words at line end — https://sjp.pwn.pl/poradnia/haslo/sieroty-na-koncu-wiersza;18684.html , https://sjp.pwn.pl/poradnia/haslo/slowa-jednoliterowe-na-koncu-wiersza;11140.html (read via search excerpts only) |
| CLDR | Unicode CLDR JSON, pl (numbers, currencies, delimiters, ca-gregorian, plurals, ordinals) — https://github.com/unicode-org/cldr-json |
| CP | Unicode mapping tables CP437, CP850, CP852 (…/VENDORS/MICSFT/PC/), CP1250 (…/MICSFT/WINDOWS/), ISO 8859-2 (…/ISO8859/) — https://www.unicode.org/Public/MAPPINGS/ |
| MAZ | Wikipedia, Mazovia encoding — https://en.wikipedia.org/wiki/Mazovia_encoding |
| KPZ | Wikipedia (pl), Kodowanie polskich znaków — https://pl.wikipedia.org/wiki/Kodowanie_polskich_znaków |
| ALT | Wikipedia, AltGr key — https://en.wikipedia.org/wiki/AltGr_key |
| KBD | Microsoft keyboard identifiers — https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-language-pack-default-values |
| STEAM | Steam client strings steamui_polish.txt — https://github.com/SteamDatabase/SteamTracking (ClientExtracted/public) |
| PS | PlayStation Polish support page — https://www.playstation.com/pl-pl/support/subscriptions/ps5-ps-plus-cloud-storage/ |
| MC | Minecraft Java 1.21.4 pl_pl.json (community-translated, shipped officially) — https://github.com/InventivetalentDev/minecraft-assets |
| WES | Battle for Wesnoth pl.po (wesnoth, wesnoth-lib, wesnoth-help; community) — https://github.com/wesnoth/wesnoth |
| FLR | Flare engine.pl.po (community) — https://github.com/flareteam/flare-engine |
| SRD | Polish SRD 5.1 excerpt, made with Rebel and matching its D&D 5e books — https://static.blackmonk.pl/file/5e-SRD_v1.0.pdf |
| DND | Wikipedia (pl), Dungeons & Dragons (Polish publishers) — https://pl.wikipedia.org/wiki/Dungeons_%26_Dragons |
| CHIP | CHIP, review of the Polish Baldur's Gate (1999) — https://www.chip.pl/1999/08/wrota-przygody |
| GRAM | Wikipedia, Polish grammar — https://en.wikipedia.org/wiki/Polish_grammar |
| HLT | M. Zamorski, "Surrounded by false friends", HLT Magazine — https://old.hltmag.co.uk/may05/sart04.htm |
| WIKT | Wikisłownik, waść — https://pl.wiktionary.org/wiki/waść |
| FONT | Google Fonts metadata (ofl/lato etc.) — https://github.com/google/fonts ; CTAN GUST fonts — https://ctan.org/pkg/antt |
| ICU / MOZ / IBM | ICU MessageFormat; Mozilla l10n best practices; IBM text-expansion table |
| OWN | Own measurement on the MC and STEAM string pairs (character counts) |

References: sjp.pwn.pl (dictionary, rules, Poradnia), wsjp.pl (cited by NF), rjp.pan.pl.

## Spelling and typography
- New spelling rules from 1 Jan 2026 (RJP; summarized in MS): capitalized names of town inhabitants (Krakowianin), capitalized brand-name products (Xbox), nie- with adjectives and adverbs written together also in comparative/superlative (niemilszy; apart only in contrast), some prefixes may be written apart (mega promocja). Older texts and some publishers follow the earlier rules; record which a title uses.
- Ordinals in digits take a period: na 10. piętrze; it may be dropped when context is clear; no period after Roman numerals or hours (RJP 11.2.4, 11.3).
- Dates in digits use periods: 1.01.2016, 11.11.1918 r.; no periods with Roman or word months: 11 XI 1918, 7 kwietnia (RJP 11.2.5). Months and weekdays lower case (RJP 8.2).
- Quotes „ ” (most common), « » or » « in special uses (RJP 20). CLDR: „ ” outer, « » inner. NF: „ ” outer, » « inner, no inner spaces. Final period goes after the closing quote (MS, RJP 11.2.6).
- Dialogue in prose starts each speaker's line with a dash (RJP: myślnik). MS: en dash for ranges without spaces (2017–2021), em dash only for emphasis; ellipsis is three dots, never four.
- Capital Ty/Twój/Pan toward the reader is an optional courtesy left to the writer (RJP 8.1.3). MS always capitalizes Ty, Twój. PS capitalizes "Twoim". STEAM writes "twojej", "twoi" in lower case mid-sentence.
- Hyphenated compounds broken at the hyphen repeat it on the next line: biało- / -czerwony (PWN-Z). Do not divide one-syllable words, acronyms, or digraphs sz rz cz ch dz dż dź (RJP 5.1).
- One-letter words a i o u w z (and A I O U W Z) are not left at the end of a line in lines over ~40 characters; this is an editorial rule, not spelling, and is relaxed in very narrow columns but kept in titles and headings; "1945 r.", "tom 4" are not split either (PWN-P). MS: use a no-break space after w, z, i and in 20 000, 60 ml.

## UI conventions (MS: Microsoft's house style)
- Address: second-person verb with the pronoun dropped ("Możesz zmienić…", "Wybierz…"); first-person plural when the product speaks ("Zalecamy…"); first-person singular when the user speaks ("Pamiętaj moje hasło"). Avoid "użytkownik" for the reader.
- Gender: MS rewrites to avoid gendered verbs ("Wprowadzone hasło jest…" rather than "Wprowadziłeś…"), and offers "kupiłeś(-łaś)" where unavoidable. This is Microsoft policy; see translation.md for game practice.
- Errors: "Nie można…" for Cannot/Unable/Failed to; "Za mało pamięci"; "Niestety" rather than "przepraszamy"; errors end with a period.
- Access keys: accented letters not allowed; duplicates allowed when no letter is left.
- Abbreviations end in a consonant; period unless the last letter matches the full word (godz., os., str.; dr, nr); keep ń in abbreviations; acronym endings after a hyphen (SMS-a). Hyphen in 30-procentowy, 32- i 64-bitowe.
- Lower case after a colon; no comma before i/oraz unless it closes an aside.

## Runtime text (ICU, MOZ, CLDR, GRAM)
- 7 cases (nominative, genitive, dative, accusative, instrumental, locative, vocative); masculine personal/animate/inanimate, feminine, neuter; in the plural masculine-personal vs all others; past tense agrees in gender (byłem/byłam) (GRAM).
- CLDR plurals: one = 1; few = 2–4, 22–24… but not 12–14; many = 0, 5–21, 25–31, 100…; other = fractions. 1 moneta, 2 monety, 5 monet, 12 monet, 22 monety, 1,5 monety. Ordinal category: other only.
- Numerals 5+ take the genitive plural and a neuter singular verb ("5 kotów stało"); masculine-personal nouns use that pattern with every numeral (GRAM).
- MC fits names into fixed templates with a head noun and a colon: "Gracz %s dołączył do gry", "Gracz %1$s został zabity przez: %2$s" (the colon avoids declining the inserted name).

## Text expansion
- IBM (space to allow): ≤10 characters +100–200%; 11–20 +80–100%; 21–30 +60–80%; 31–50 +40–60%; 51–70 +31–40%; >70 +30%.
- OWN, characters pl/en: MC 6,788 pairs total ×1.16 (≤10 chars ×1.31, 11–20 ×1.21, >70 ×1.08); STEAM 3,981 pairs ×1.07 (≤10 chars ×1.24). Long words make wrapped text need more lines than this ratio.

## Encodings (CP, MAZ, KPZ)
| Encoding | ą ć ę ł ń ó ś ź ż / Ą Ć Ę Ł Ń Ó Ś Ź Ż |
|---|---|
| CP852 (DOS Latin-2) | A5 86 A9 88 E4 A2 98 AB BE / A4 8F A8 9D E3 E0 97 8D BD |
| Mazovia (CP667) | 86 8D 91 92 A4 A2 9E A6 A7 / 8F 95 90 9C A5 A3 98 A0 A1 |
| cp1250 | B9 E6 EA B3 F1 F3 9C 9F BF / A5 C6 CA A3 D1 D3 8C 8F AF |
| ISO 8859-2 | B1 E6 EA B3 F1 F3 B6 BC BF / A1 C6 CA A3 D1 D3 A6 AC AF |
| AmigaPL (decimal) | 226 234 235 238 239 243 244 250 251 / 194 202 203 206 207 211 212 218 219 |
- CP437 and CP850 contain only ó (A2) and, in 850, Ó (E0); every other Polish letter is missing.
- Mazovia: designed 1984 for the Mazovia 1016 PC clone, adopted by the National Bank of Poland 1986, widely used; keeps all CP437 block graphics. Variants: ś at 9D (Mazovia 157); ć 87, Ć 80 (Fido); złoty sign at 9B; „ 9D, ” A9 (FreeDOS CP790) (MAZ).
- CP852 drops 20 of CP437's box-drawing/block glyphs (the mixed single/double lines ╡╢╖… and ▌▐) (CP, compared here).
- cp1250 and ISO 8859-2 differ for ą ś ź Ą Ś Ź; cp1250 has „ ” – — … at 84 94 96 97 85, ISO 8859-2 has none of them (CP).
- Many more Polish encodings existed (ELWRO-Junior, IEA-Świerk, CSK, Cyfromat, DHN, TeXPL, xJP…); many unofficial standards were in use (KPZ).
- Windows: LCID pl-PL 0x0415, ANSI code page 1250 *unverified here*; keyboards Polish (Programmers) 00000415, Polish (214) 00010415 (KBD).
- Programmers' layout: US keys plus AltGr (right Alt): a→ą c→ć e→ę l→ł n→ń o→ó s→ś x→ź z→ż, u→€; it is the de facto standard and "nearly all PCs in Poland" use it. Windows treats Ctrl+Alt as AltGr, so Ctrl+Alt+letter shortcuts collide with Polish letters (ALT).

## Locale formats (CLDR unless noted)
| Item | pl-PL |
|---|---|
| Number | 1234,5 ; 12 345,5 (group U+00A0; minimumGroupingDigits 2) |
| Currency | 1234,56 zł (pattern `#,##0.00 ¤`); NF: space before a currency sign (5 $) |
| Percent | 50% (NF: no space) |
| Short / long date | d.MM.y (31.12.2026) / d MMMM y (31 grudnia 2026; genitive month names) |
| Months stand-alone | styczeń … grudzień; format forms stycznia … grudnia |
| Time | HH:mm (18:30); NF subtitles 14.15 |
| Ordinals | 1. 2. 3. (RJP) |
| Quotes | „ ” then « » (CLDR) or » « (NF) |

## Subtitles (NF)
- 42 characters per line, at most 2 lines, one line unless over 42; bottom-heavy.
- Reading speed: adults 17 cps, children 13; SDH 20 / 17.
- Dual speakers: "- " at line start. One … character (U+2026); typographic apostrophe.
- Numbers 1–10 in words, above 10 in digits; a number starting a sentence in words.
- Italics for voices not in the scene, voice-over, lyrics, titles; never for emphasis. Profanity at the same strength, never censored.

## Game terms
| English | Polish | Source |
|---|---|---|
| Settings / Options | Ustawienia / Opcje | STEAM, MC, WES |
| Controls | Sterowanie | MC |
| New Game / Continue | Nowa gra / Kontynuuj | FLR (as "Nowa Gra"), STEAM, MC, WES |
| Save / Load Game | Zapisz / Wczytaj grę | WES, FLR, MC |
| Quit Game / Back to Game | Wyjdź z gry / Powrót do gry | MC, FLR |
| Delete / Cancel / Back | Usuń / Anuluj / Wstecz, Wróć | STEAM, MC, WES |
| Inventory | Ekwipunek | STEAM, MC, FLR |
| Quests / Log | Zadania / Dziennik | FLR |
| Achievements | Osiągnięcia | STEAM |
| Screenshot | Zrzut ekranu | STEAM, MC |
| Difficulty Easy/Normal/Hard | Poziom trudności Łatwy/Normalny/Trudny | MC, WES |
| Level / Abilities / Defense / Damage | Poziom / Umiejętności, Zdolności / Obrona / Obrażenia | WES, FLR |
| HP / XP / MP (movement) | PŻ / PD / PR | WES |
| Download / Upload | Pobierz / Prześlij | PS, STEAM |
| Saved data / Console | Zapisane dane / Konsola | PS |
| Mouse / Controller / Space key | mysz / Kontroler / Spacja | MC, STEAM |

**D&D in Polish:** TM-Semic published AD&D 2nd edition, ISA the 3rd, 3.5 and 4th, Rebel the 5th; core books Podręcznik Gracza, Przewodnik Mistrza Podziemi, Księga Potworów (DND). Rebel-line 5e terms (SRD): punkty wytrzymałości (PW), Klasa Pancerza (KP), Kość Wytrzymałości, punkty doświadczenia (PD), rzut obronny, test cechy, premia z biegłości, ST (DC), ułatwienie/utrudnienie (advantage/disadvantage), komórki czarów, sztuczka (cantrip), czar 1. kręgu, Mistrz Podziemi (MP), inicjatywa; Siła, Zręczność, Kondycja, Inteligencja, Mądrość, Charyzma; praworządny/neutralny/chaotyczny, dobry/zły; classes Barbarzyńca, Bard, Czarownik (Warlock: Magia paktu), Druid, Kleryk, Łotr, Łowca (Ranger), Mag (Wizard), Mnich, Paladyn, Wojownik, Zaklinacz (Sorcerer); krasnolud, elf, niziołek, gnom, półork; coins sz/ss/sm (sztuki złota/srebra/miedzi).
Games use PŻ (punkty życia, WES) where D&D uses PW: choose per title.

**Localization tradition:** CD Projekt published Baldur's Gate fully in Polish in 1999 ("w pełni spolszczone"), with well-known stage and screen actors in the voice cast (CHIP).

## False friends (HLT)
actually ≠ aktualnie (currently), eventually ≠ ewentualnie (possibly), pension ≠ pensja (salary), lunatic ≠ lunatyk (sleepwalker), data ≠ data (date), novel ≠ nowela (short story), obscure ≠ obskurny (shabby), carnation ≠ karnacja (complexion), process/proces (also trial), civil/cywilny (no "polite").

## Not yet confirmed by a source checked here
sympathetic/sympatyczny and ordinary/ordynarny (seen only in a search excerpt); Pan/Pani and Wasza Wysokość conventions toward the player in Polish-published RPGs; waść/waćpan in fantasy speech (WIKT only marks waść "daw.", old address among the gentry); Baldur's Gate (1999) and ISA 3e term lists; PlayStation "Trofea"; "Misja" vs "Zadanie" across genres; cp1250 as the Polish ANSI code page; DOS KEYB PL with code page 852; the single-voice lektor tradition.
