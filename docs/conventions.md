# Transcription conventions

These are the rules by which the four lifetime editions (the 1866 journal, and the books of 1867, 1870 and 1877) are transcribed in the TEI files in [`../tei/`](../tei/). They also apply to italic in the 1926 text (section 9). Where a rule names a count, the count is of the places in the published TEIs.

## 1. Principle

- **Diplomatic.** The TEI says what this printing prints, letter for letter, and nothing about other editions. Pre-reform orthography (ѣ ъ і ѳ), «е» and «ё» are kept exactly as printed. Nothing is modernised or regularised.
- **Record state, do not interpret.** Differences between editions are relations. They are kept in the comparison tables ([`../variants.tsv`](../variants.tsv), [`../links.tsv`](../links.tsv)), never inside an edition's TEI. No markup says who made a change.
- **Every reader takes the printed side** (`<sic>`, `<orig>`), so marking a misprint changes no comparison table.

## 2. Spelling

Spelling is recorded as printed, without markup:

- spelling variants of the time («вскачъ», «распросовъ», «расчитывать», «Реслихъ», «такаго»);
- inconsistent spellings (распросовъ/разспросовъ, Замѣтовъ/Заметовъ);
- dialect and accent forms (Amalia Ivanovna's «вороваль», «Карль»);
- doubled words at line breaks («и | и», «изъ изъ»);
- possible but odd readings («извѣстно чему», «поласкалась»).

There is one `<orig>/<reg>` in the corpus: 1866 «буфонъ» → «буффонъ».

Final ъ for ь and ь for ъ count as spelling, not as misprints: 1867 «остановиласъ», «пятнадцатъ», «честъ», «чутъ», «вскачъ»; 1877 «ключь», «оченъ», «оставъ»; 1866 «перъ».

## 3. Misprints: `<choice><sic>printed</sic><corr>intended</corr></choice>`

- **A misprint** is a non-word, or a real word in an impossible construction («въ ска-|мейкѣ» → «къ», «Самъ бывшая хозяйка»).
- **An obvious wrong or turned letter** is a misprint: a whole, clean letter of another kind (a wrong sort).
- **A typographic defect is not a misprint.** A letter judged badly printed (broken or worn type) is written as the intended text, without markup (1870 «Это» for the printed «Эго»). Each place is judged on the scan. There is no blanket rule by letter pair for these hand-set books.
- **A letter that did not print** is a misprint. The `<sic>` holds the printed letters closed up or with the gap («одолѣо», 1877 «Ду я», 1867 «по ильное»).
- **A word space missing or added in print** is a misprint too (1867 «тратитъли», «на дѣется», 1877 «имѣюее», «вовсене»).
- A turned letter with no Cyrillic equivalent is shown by its nearest look-alike: 1877 «чәртей» (a turned е shown as ә).
- A hyphen-like mark between two separate words is a speck: the words stand apart (1867 «сама не»).
- The `<corr>` is in that edition's spelling (1870 «исдрогшая»).
- A misprint divided across a line keeps its `<lb>` inside `<sic>`. A defect or a corrected word keeps the `<lb>` in place («Рас-|кольниковъ»).
- **What a `<sic>` covers.** Only the misprinted word, or the printed pieces of one misprinted word. A correct neighbour stays outside.

The cases where a correction does not fall on exactly one printed word are listed below.

*Eight places in 1877 where the `<sic>` marks only the wrong word and its correct neighbour stays outside, the printed text unchanged:*

| token id | printed | `<sic>` → `<corr>` |
|---|---|---|
| 1877.I.z_page_77_l16.2 | изъ толпѣ | толпѣ → толпы |
| 1877.I.z_page_117_l00.4 | было такаго | было → была |
| 1877.I.z_page_319_l28.3 | къ свою | къ → въ |
| 1877.II.z_page_110_l14.8 | на его | его → него |
| 1877.II.z_page_116_l15.4 | Въ ничего | Въ → Вы |
| 1877.II.z_page_266_l20.5 | кажется до | кажется → касается |
| 1877.II.z_page_308_l05.5 | Но вопросы | Но → На |
| 1877.II.z_page_309_l07.4 | Самъ бывшая | Самъ → Сама |

*One misprinted word printed as several tokens (16 places).* The `<sic>` covers all the pieces, and one `<corr>` corrects them together. The last column says what the print shows, as the `<sic>` records it. It is inferred from the markup and is not classified further.

| first token id | printed | `<corr>` | what the print shows |
|---|---|---|---|
| 1867.II.z_page_67_l29.1 | на дѣется | надѣется | a space inside the word |
| 1867.II.z_page_189_l23.2 | по ильное | посильное | a letter not printed, leaving a gap |
| 1870.z_page_54_l57.4 | милосты и | милостыни | a letter not printed, leaving a gap |
| 1870.z_page_118_l08.4 | тотчасъж е | тотчасъ же | the word space one letter late |
| 1870.z_page_145_l74.8 | Рас,\|кольникова | Раскольникова | a comma for the line-end hyphen |
| 1870.z_page_222_l86.2 | б льшаго | бо́льшаго | a letter not printed, leaving a gap |
| 1877.I.z_page_56_l34.6 | Великолѣ но | Великолѣпно | a letter not printed, leaving a gap |
| 1877.I.z_page_137_l04.5 | изъ за-чего | изъ-за чего | the hyphen and the space exchanged |
| 1877.I.z_page_160_l17.2 | напряженно игривую-реляцію | напряженно-игривую реляцію | the hyphen and the space exchanged |
| 1877.I.z_page_211_l20.5 | ив сегда | и всегда | the word space one letter late |
| 1877.I.z_page_267_l29.6 | Ду я | Дуня | a letter not printed, leaving a gap |
| 1877.II.z_page_155_l17.6 | п тихоньку | потихоньку | a letter not printed, leaving a gap |
| 1877.II.z_page_186_l02.10 | Ин аче | Иначе | a space inside the word |
| 1877.II.z_page_188_l11.6 | Ивано на | Ивановна | a letter not printed, leaving a gap |
| 1877.II.z_page_209_l18.5 | неб сь | небось | a letter not printed, leaving a gap |
| 1877.II.z_page_240_l34.8 | с домъ | содомъ | a letter not printed, leaving a gap |

1877 «чәртей» (1877.I.z_page_246_l31, a turned е shown as ә) is one printed word with a one-word misprint. In the token table «ә» is one of its letters, so the word is one token.

*A word the print omits* (an empty `<sic>`, 1 place): 1866 «— вы вѣрите?» → «— А вы вѣрите?» (1866.63.z_page_735_l12, vol. 63). The token table gives «А вы» as the `corr` of «вы».

*A printed character to delete* (an empty `<corr>`, 2 places in 1866): the comma in «Дуня отрицательно, повела головой» (1866.66.z_page_139_l11.3), a token of its own whose `corr` is therefore empty, the same as no correction; and the «д» in «девятагод» (1866.61.z_page_516_l11.9), whose token keeps `corr` «девятаго».

*The `choice` column.* In the token tables, every token a `<choice>` touches (or that carries the word an empty `<sic>` omits) names the id of the first token of that choice in its `choice` column. `corr` is kept only on that first token and may be empty (delete). To read the corrected text:

- a token whose `choice` is its own id reads its `corr`;
- a token whose `choice` names another token is left out;
- a token with no `choice` reads `text`.

So the 16 split misprints read once («Дуня», not «Дуня Дуня»), and the comma to delete is distinguished from a token with no correction. See [tokenisation](tokenisation.md).

*Counts of marked misprints*, as last counted: 1866 57, 1867 66, 1870 115, 1877 144.

## 4. Damaged, blank and doubtful type

- A blot on the scan that hides printed text: `<unclear reason="blot">` around the hidden letters (1877 p. 177 «что их»).
- **A letter whose type left no ink** (a blank slot; the word is clear): `<supplied reason="illegible">`, with `cert="low"` where the letter is itself a choice («бр[е]згливо»).
- **Damaged but legible type** stays plain text.
- **A doubtful letter** (damaged type or a wrong sort, cannot tell): the TEI reading is kept and marked `<unclear reason="recheck">` until it is decided on the scan; then the `<unclear>` is removed. None is open now.

## 5. Stress marks

- **The printed form**, grave U+0300 or acute U+0301, as a combining character directly after the vowel.
- Decomposed only: the precomposed «ѐ» (U+0450) splits a word for the tokenizer.
- The comparison folds grave and acute together, so the shape is not a variant.
- **Marks on е** are recorded as printed too: 1867 3, 1870 2, 1877 7 («всѐ-таки», «нѐужели», «дажѐ» …, and the acute «впе́реди»).

## 6. Punctuation and spacing

- Every printed mark is transcribed. The ellipsis keeps the number of dots printed («...», «....»; in 1877 three dots and a raised fourth mark are «....»).
- **Not recorded:** the compositor's space before , ; : ! ? ) » and after «.
- **Dashes:** a space on each side, the Russian convention, also where the print sets «,—» close. A line start or end counts as a space.
- Kept close, as printed: abbreviations with a dash («С—мъ», «К—ну», «въ —ю», «на —скій», 91) and ranges of numbers («двѣ—три», «три—четыре», «часъ—другой», 5).
- Dot leaders: spaced dots, counted on the scan. A full row is its own `<p>`.
- **Running quotation marks** repeated at the start of every line of a quotation: kept, as `<c type="runningQuote">` (1866 32, 1867 39, 1877 33; 1870 prints none).

## 7. Lines and line-end hyphens

- Every printed line starts with `<lb facs="#zone">`, the zone on the scan.
- A word divided at a line end: `<lb break="no"/>`, the printed hyphen kept before it. By default the hyphen is soft and is dropped in the reading text. A lexical hyphen at a line end («какъ-|то», «можетъ-|быть», «все-|таки») also has `rend="hard"` and is kept.
- A hyphen is hard when the compound occurs mid-line elsewhere, or the continuation is то / нибудь / либо / таки / съ / ка after a common word. Doubtful cases are read on the scan.

## 8. Paragraphs and structure

- A paragraph starts where the first line is indented, measured on the line zones and read on the scan.
- **Verse and letter closings.** A song is `<lg type="song">` with one `<l>` per printed line (the `<lb>` stays inside the `<l>`). A letter closing is `<ab type="closer">` holding its lines. Prose that resumes flush after them is `<p rend="no-indent">`, which is not a paragraph start. In 1866 a sentence that runs over a verse line or a block boundary is divided: the new part takes the old id plus a letter, and the parts carry `@part` (I, M, F). All four editions print the same 11 songs and 2 closings this way, so all four TEIs have the same blocks.
- A quoted line printed *inside* a word broken across lines (1877 II p. 191: «ро-», then the sung line «Въ полдневный жаръ, въ долинѣ Дагестана....», then «мансъ») is a `<quote>` on its own line. The word continues with `<lb break="no"/>` on the next line. The comparison reads the quotation after the completed word.
- Part and chapter titles are `<head>`.

## 9. Forme work and furniture

- Running heads, page numbers, signatures and catchwords: `<fw>` as printed, on every page where they occur. Page numbers are digits only. They are not reading text.
- 1866: installment signatures are `<byline>`. Continuation notices «(До слѣд. №.)» are `<fw type="continuation">`.
- Italic is `<hi rend="italic">` in 1866, 1867, 1870, 1877 and the 1926 text, every place read on the scans. Extent: **words only**. Punctuation counts only where it falls between two italic words. A suffix printed in roman stays outside («*своя*-то», «*мно-го*-то»). Titles, foreign words and signatures are recorded as printed, like any other italic. No spaced type was seen at the places read.
