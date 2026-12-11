# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Polish.

**Before release, compare the translation with the source line by line.** Format checks (length, encoding, tokens, untranslated text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper woman became a "haughty scholar"; a fortress's chief administrator became a "timid young apprentice", and that voice entered dozens of lines.
  - In Polish the damage is larger: a wrong gender changes every past-tense verb and adjective the character says about themselves (byłem/byłam, gotowy/gotowa, sam/sama), and a wrong address form changes every verb and pronoun aimed at the player (masz/ma Pan).
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: the narration at first appearance ("A tall, matronly woman ...").
  2. Counts of he / she pronouns in narration.
  3. All of the character's lines (at least the original manner: polite or coarse, broken speech).
- **Record per character:** gender (write "unknown" explicitly), how they address the player (ty / Pan-Pani / Wasza Wysokość…), own formality, quirks. No gendered self-reference and no coarse slang or archaic forms for a character without evidence.
- **Do not group characters by English name alone.** Use "file (town) + name"; different people share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk. Split the code by file or town where possible; otherwise write for the speakers who actually use the line and list the exceptions for hand fixes.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples: general-goods Plate translated as "zbroja płytowa" (should be talerz), general-goods Scales as "łuski" (waga), Divine Host as "gospodarz" (zastęp).
  - Comments in item definitions ("crap items", "junk") and presence in ability lists are clues.
- **Do not fix homographs to one glossary translation** (Ward = rank title vs magical ward; Bolts = bełty vs pioruny). Translate each name-field entry separately.
- **Every glossary noun carries its gender and case forms.** A wrong genitive or instrumental in the table spreads to every template that uses it.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting letters into a different name is not.**
  - Not allowed: Drake → "Smok"; Glantris → "Glatris".
  - Always keep personal names; shorten the title ("Trinket Mage Pryss" → "Magini Pryss" is fine; "Magini Błyskotek" loses the name). The sheet decides mag/magini.

## Procedure

```
1 make review jobs (character sheet -> glossary -> body text)
2 review sheet/glossary jobs in parallel -> human checks and applies -> push terms into body text
3 rebuild body jobs (to carry the fixed sheet/glossary) -> review in parallel
4 human checks (read every meaning-type fix) -> apply -> format checks + lints -> build -> release
```

### 1. Make jobs
Three kinds; one job = 1,000–2,000 lines (~400 units).

- **Character-sheet job:** per character:
  - current notes
  - English introduction
  - he-type / she-type counts in narration
  - number of lines and sample translations (PL examples), including the address form and self-reference gender actually used
- **Glossary job:** per term:
  - English, current translation, gender and case forms
  - kind (person, monster, item, ability, quest name, in-text term)
  - length limit and abbreviation, if any
  - definition notes (comments in definition files)
  - usage examples
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker}` with EN / PL, the length limit, and a hint whether it is a fragment displayed joined to its neighbors (runtime-assembled, %s with unknown case or gender).
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `Note:` lines (see the lint lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON.
  - Shape: `{"key", "type", "why", "pl"}`
  - `type`: meaning / omission / addition / register / speaker / term / fragment / agreement / case
  - `pl`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token rules, length limit, delimiter count, leading/trailing whitespace, missing diacritics, numeral lint.

### 4. Human check and apply
- **meaning / omission / addition / speaker / fragment: read all, with source, old and new side by side.**
- register / term / agreement / case: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for Polish (`Note:` lines and post-checks)
- **Self-reference gender vs sheet:** female speaker with `\b\w+łem\b`, `\b\w+łbym\b`, "gotowy", "sam", "pewien", "zmęczony", "wdzięczny"; male speaker with `\b\w+łam\b`, `\w+łabym\b`, "gotowa", "sama", "pewna".
- **Addressee gender vs player gender token:** `\b\w+łeś\b` / `\b\w+łaś\b`, "Pan"/"Pani" in a line that is not split per gender; bracket forms `(-aś)`, `(-a)` in dialogue.
- **Register mix:** ty-verbs (masz, jesteś, możesz, chcesz, twój) and Pan/Pani in one speaker's lines; "Pan"/"Pani" followed by a 2nd-person verb within a few words (`\bPan(i|a|u)?\b[^.?!]{0,20}\b(masz|jesteś|możesz|chcesz)\b`).
- **Numerals:** a digit 2–4 (not 12–14) followed by a noun in the genitive plural, or 5+ followed by a nominative plural; check nouns from the glossary with their forms (2 monety, 5 monet). With 5+ the verb should be neuter singular.
- **Case after prepositions and in slots:** `%s` after brak/bez/do/od/dla (genitive), z/ze/przed/nad/pod with an instrumental meaning, w/we/na/o/przy (locative) when the table gives only nominatives; flag every slot whose case is not tagged.
- **Missing diacritics:** sie, moze, juz, takze, wiecej, prosze, dziekuje, mozesz, zloto, zycie, zolw, swiat, wejscie, wyjscie. Many hits mean an ASCII fallback in the encoding or font step; fix the pipeline, not the lines.
- **Neighbouring-language drift:** letters ř ě ů č š ž ť ď ň ý (Czech/Slovak) outside names; Cyrillic letters inside Latin words (lookalike а е о р с); "je" for "jest"; English word order with stacked adjectives.
- **False-friend pairs** (EN word → PL word in the same unit): actually/aktualnie, eventually/ewentualnie, pension/pensj-, lunatic/lunatyk, novel/nowel-, data (date), sympathetic/sympatyczn- and ordinary/ordynarn- (review only).
- **Punctuation:** no comma before że, który/która/które/którzy, aby, żeby, gdy, bo, ponieważ (`[^,\s]\s+(że|któr\w+|aby|żeby|gdy|ponieważ)\b`; "mimo że", "chyba że", "tak że" take the comma before the pair); a comma before i/oraz/lub (often an English habit; fine when it closes an aside); English quotes “ ” where the style sheet says „ ”.
- **Capitalization:** Title Case in labels ("Nowa Gra"); inconsistent Ty/twój against the style sheet; month or weekday names capitalized.
- **Length and abbreviations:** same abbreviation for the same term everywhere (PŻ, not HP in one screen and PW in another); counts of each spelling variant of a name or term, including inflected forms.

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every EN clause, subject, object, negation and number to PL.
- Errors to catch:
  - **Polysemy and syntax misreadings.** "Haste is requested" (hurry, please) → "Prosi się o Przyspieszenie" (spell name); "So I gathered" (so it seems) → "Więc zebrałem"; "more than one space" (two or more squares) → "więcej niż jedna spacja".
  - **Subject/object reversal.** "You know what I know", "If I were you".
  - **Negation, wish and certainty confused.** "I hope ..." → "to musi być ..."; "You can't return" → "Nie musisz wracać".
  - **Literal idioms.** "as far as I can throw one"; "rolls her eyes" → "toczy oczami" (przewraca oczami).
  - **Onomatopoeia misread.** "Hawk! Ptooo!" (hawking and spitting) → "Jastrząb!".
  - **False friends**, and **"it" given the English gender** instead of the Polish noun's (tarcza → ona).
  - **Wrong case or agreement** of a name or item, especially in inserted fragments.
  - **Omitted sentences and additions** not in the source.
  - **Speaker swaps:** player-side lines translated as NPC lines.
- Register: the sheet is the authority, narration's he/she overrides it. Party lines follow the player character's gender through a gender token (add one in the patch if the engine lacks it). Narration does not address the party in a register that contradicts the style sheet.
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect length limits and token rules. When fixing register, fix every verb, pronoun and possessive in the line (masz / ma Pan, twój / Pana, ciebie / Pana).
- Do not "fix" correct Polish into Microsoft style (impersonal or gender-neutral rewording of dialogue), and do not replace natural -no/-to system messages ("Zapisano grę") with personal forms either.
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Register fixes applied to a different character with the same name (giving a young female ghost another ghost's archaic "waść").
- Names over the length limit; fixes that cut letters from a name or replace part of it with another word.
- Fixing a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some entries cannot be fixed within limits, keep them all consistent).
- With English-keyed lookup, rewording a one-word shared fragment (verb "break" in DidX, standalone "more"/"less") for one context; every other use of that English changes too. Same for putting a single case or gender ending on a fragment inserted at run time.
- Rewriting a line shared by both player-gender paths into one gender, or flattening it into neutral wording; split it per gender instead.
- Conforming to general words in an auto-built bilingual table (capitalized ordinary words: Great, Around, A rope). Build those tables only from proper-noun-like terms: multi-word, all-capitalized entries.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates the current text, pick one, unify via manual.json (Caves of Qud).
- Switching a title's chosen stat set (PŻ ↔ PW, Ty ↔ ty) in only some lines.
- Reviewer Polish that reads unnaturally. Where English leaves gender or relation open (cousin, friend, sibling, singular they), decide in Polish, record it in the sheet, and rewrite the line by hand.
