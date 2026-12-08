# Variant typology 1.0

This is the typology used by [`../classes.tsv`](../classes.tsv). Every row of that file names its typology version (`1.0`). The places it classifies are those of [`../variants.tsv`](../variants.tsv): places where some edition differs from 1877.

The typology gives one vocabulary for every difference, lifetime and modern alike, with definitions and examples from the corpus. No ontology is adopted. Section 6 maps the terms to two existing vocabularies.

## 1. Principles

1. **A transition is classified, not a reading.** A label describes the change from one edition to another along a step. The same place can carry different labels on different steps.
2. **Separate facets, not one flat list.** One label would answer different questions: "omission" is an operation, "spelling" a level, "misprint" a cause. Every transition gets one value per facet.
3. **Category, certainty and evidence are different things.** Certainty has its own field (`cert`).
4. **The editions stay separate.** The classification is a table beside the editions. The TEI files are not merged.
5. **Punctuation is recorded and classified only coarsely** in 1.0 (level `punctuation`, no subtypes).
6. **The classes do not say who made a change.** For lifetime steps `revision` does not distinguish author, editor or compositor.

## 2. What is classified

Each place of `variants.tsv` is classified per step:

| step | what it is |
|---|---|
| 1866 → 1867 | the journal revised into the book |
| 1867 → 1870 | the second book edition |
| 1867 → 1877 | the third book edition |
| 1877 → 1926, SS1957, LP1970, PSS1973, SS1989, PSS2016 | the later editions against the last lifetime text |

The pair 1870 and 1877 is compared, but no 1870 → 1877 step is classified.

A place gets a class on a step only if the two editions of that step differ there. Differences explained by the conversion rules (the 1918 and 1956 spelling rules and each edition's house style: ё, capitals, dropped stress marks, …) are not places and are not classified. The origin values `conversion` and `editorial ё` therefore do not occur.

## 3. Columns of `classes.tsv`

Place, step, `operation`, `level`, `subtags`, `origin`, `cert`, `typology` (= `1.0`).

| facet | values in 1.0 |
|---|---|
| `operation` | `substitution`, `omission`, `addition`, `transposition` (with the partner place), `complex` |
| `level` | `spelling` (with `subtags`, see below), `form` (including `-ою/-ой`), `function word`, `lexical`, `abbreviation`, `punctuation` (no subtypes: a mark replaced, added or omitted). Empty for `omission`, `addition`, `transposition`, `complex` |
| `origin` | lifetime steps: `revision`, `misprint`, `misprint corrected`, `eye-skip`. Steps 1877 → later edition: `1877 misprint corrected`, `emendation from <editions>`, `abbreviation expanded`, `modern variant: <edition>`, `editorial normalisation: <editions>`, `editorial conjecture` |
| `cert` | `certain`, `probable`, `open` |

A place with several simple changes in one unit gets one row per part.

## 4. Operation (what happens to the tokens)

| value | definition | example |
|---|---|---|
| `substitution` | aligned tokens differ; same number of tokens or a 1:1 replacement | «полѣзла» → «пошла» (1/I, 1866→1867) |
| `omission` | tokens of the earlier edition are absent in the later | «пустой» → ∅ (1/I, 1867→1877) |
| `addition` | tokens absent in the earlier edition are present in the later | ∅ → «разъ» (1/II, 1867→1877) |
| `transposition` | the same tokens in another order. Also an omission and an addition of the same words in adjacent units, with at least one word of the text between them | «былъ шагахъ въ тридцати» (1867) / «былъ въ шагахъ тридцати» (1877) (2018 list, p. 153) |
| `complex` | a combination that the other values cannot describe as one operation | «не жалѣй» → «распявъ пожалѣй» (1/II, 1866→1867) |

Notes:

- The alignment never puts a moved word into one unit. It splits it into an omission and an addition of the same word in adjacent units. Such a pair is labelled `transposition` (both units) when the units are adjacent (consecutive unit numbers, same chapter) and at least one word of the text lies between them, so that the moved word passes over it. A punctuation mark moved past a word («что «она» → «что она «») is not a transposition.
- `complex` is used only for a change that no combination of the other values describes. A unit that holds several simple changes is labelled by its parts, joined by « + » («покамѣсть прощайте-съ» → «покамѣстъ прощайте»: `spelling:ъ/ь + omission`; «и надолго» → «на долго»: `omission + spelling:word-division`). A part that is another word, or words cut where others are added, keeps the unit `complex`.

## 5. Level (what kind of difference; for substitutions)

| value | definition | subtags (several may co-occur) |
|---|---|---|
| `spelling` | the same word form written differently | `stress`, `case`, `word-division`, `hyphen`, `ъ/ь` (final hard/soft sign), `yo` (ё), pre-reform letters (`yat`, `i`, `fita`, `izhitsa`), `hard-sign`, reform endings (`ending-ago`, `ending-yya`, `eya`, `one-oni`), `ending`, consonant spellings (`z-s`, `ras-s`, `roz-raz`, `double`, `nn`, `soft-sign-hush`), vowel after hushers (`hush-o`, `hush-root`, `ts-e`), lexical spellings of the 1956 rules (`1956:чорт`, `1956:извощ`, `1956:мущин` …), individual or period spellings (`давича`/`давеча`, `пожалуста`/`пожалуйста`) |
| `form` | the same lexeme in another grammatical or derivational form: ending, aspect, number, gender, diminutive | |
| `function word` | one conjunction, particle, preposition or pronoun for another | |
| `lexical` | another word | |
| `abbreviation` | one edition writes a word short, the other in full | |
| `punctuation` | a mark replaced, added or omitted; no subtypes | |

Examples:

- `form`: «себѣ» → «себя» (1/I, 1866→1867); «иными» → «инымъ» (1/I, 1867→1877); «-йдти» → «-йти». Forms of one pronoun («та же» → «то же») are `form`, not `function word`. The two endings of the instrumental, -ой/-ою and -ей/-ею, are `form` (`-ою/-ой`), not `spelling`.
- `function word`: «то» → «но» (1/II, 1867→1870); «въ» → «на» (1/II, 1867→1877).
- `lexical`: «сахару» → «сухаря»; «зимняго» → «козьяго» (1/I–II, 1866→1867).
- `abbreviation`: «то-есть» → «т. е.» (1867→1870); «г.» → «господин» (1877 → a later edition). The short side is followed by a full stop.

The 1918 endings (-аго, -ыя, ея, онѣ) are morphological in shape. They are classed as `spelling` because the decree prescribes them. Dostoevsky's «разказъ» is a spelling too (`z-s`, `ras-s`). Spellings of his own and spellings of the time («разказъ», «пожалуста», «давича») are not separated: they stay `spelling`.

## 6. Origin (how the transition came about, as far as the evidence shows)

Lifetime steps:

| value | definition |
|---|---|
| `revision` | a change that is not a misprint; author, editor or compositor are not distinguished. It is the default for non-misprints |
| `misprint` | the later edition prints an error (a `<sic>` of the later TEI) |
| `misprint corrected` | the later edition corrects a `<sic>` of the earlier |
| `eye-skip` | an omission between two occurrences of the same word or ending (saut du même au même) |

A typographic defect (a broken or worn sort) is not a variant: the TEI holds the intended letter with no mark. A letter that did not print, and a missing or added word space, are recorded as misprints (`<sic>`/`<corr>`; see [conventions](conventions.md), section 3), and so appear as `misprint`.

Steps 1877 → a later edition:

| value | definition | example |
|---|---|---|
| `1877 misprint corrected` | the later reading is the `<corr>` of a 1877 `<sic>` | |
| `emendation from <editions>` | the later reading is attested in an earlier lifetime edition | `emendation from 1866, 1867, 1870` |
| `abbreviation expanded` | 1877 abbreviates, the later text writes out | «г.» → «господин» |
| `modern variant: <edition>` | one later edition alone has the reading: its misprint or its own reading | LP1970 «прикоснуля», «Иванована» |
| `editorial normalisation: <editions>` | two or more later editions share a reading that no spelling rule prescribes | «мачихи» → «мачехи», «раздумьи» → «раздумье» |
| `editorial conjecture` | a reading with no witness behind it, judged by the editor | |
| `1926 (modern editions not compared)` | release 1.0 only, step 1877 → 1926 on a punctuation place: 1926 differs from 1877 and no lifetime edition has its reading; whether the modern editions agree is not stated, because their punctuation is not published before 1.1 | |

A reading not found in any lifetime edition and not produced by a conversion rule is one of the last five values above.

## 7. Certainty

The values of `cert` are `certain`, `probable` and `open`.

A misprint is only what the scan reading marked with `<sic>`. Guesses that a form is a misprint because it is graphically near another or the form is found elsewhere are not made. The 126 lifetime places where such a guess was possible are differences, not misprints, and are classed by level.

## 8. Not in 1.0

- Marking (whether an earlier form carries linguistic evidence: character speech such as Amalia Ivanovna's «пришоль», «Карль», or a period form such as «пройдти», «серіозно»). There is no checked list of marked forms yet. Such forms are `spelling`.
- `editorial conjecture`: the value exists, but no reading carries it yet. The candidate readings are `editorial normalisation` or `modern variant` until they are classified.
- The modern editions' punctuation: on punctuation places their readings are `not compared`, the steps 1877 → modern edition are not classed, and the step 1877 → 1926 says nothing about them (origin `1926 (modern editions not compared)` where it would name them). It comes in 1.1, once the modern lines with a difference are read on the scans.
- Subtypes of punctuation (semicolon → colon, a comma before a subordinate clause, …).
- Who decided a class, and the evidence it rests on (scan read, listed in an earlier list, collation only): the individual reading records are not published. See [reading method](reading_method.md).

## 9. Mapping to other vocabularies

| here | CAO (w3id.org/cao) | Stemmaweb (Andrews) |
|---|---|---|
| omission | ReadingType `omission` | none |
| addition | ReadingType `addition` | none |
| transposition | ReadingType `transposition` | relation `transposition` |
| eye-skip | ReadingCause `homeoteleuton` / `saut-du-meme-au-meme` | none |
| misprint corrected, emendation from <editions> | ReadingType `correction` | none |
| editorial conjecture | ReadingType `conjecture` | none |
| spelling | not in CAO | orthographic variant |
| form, function word | not in CAO | syntactic / grammatical variant |
| lexical | not in CAO | semantic relation |

The terms for Stemmaweb are those used in Andrews and Macé, "Trees of Texts". The exact names of its relation types have not been checked against its documentation. The orthographic side (conversion across a spelling reform, marked forms) has no equivalent in either vocabulary.

## 10. Versions

A later release that changes the typology adds a section here (what changed and why) and raises the version: 1.1 for an added value or facet, 2.0 for a changed definition. Classes of earlier releases are never rewritten. Counts from different typology versions are not compared without the mapping between them.
