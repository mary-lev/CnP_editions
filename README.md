# Crime and Punishment: A Documentary Corpus and Digital Variorum, 1866–2016

Version 1.0.0 (2026-12-08). The DOI is minted on release.

The complete text of the four editions of Dostoevsky's *Преступленіе и наказаніе* printed in his lifetime — the
1866 journal (*Русскій Вѣстникъ*) and the books of 1867, 1870 and 1877 — and of the 1926 edition, each as printed
and linked line by line to its page images; the word-by-word comparison of every one of these editions with every
other; and the differences of five Soviet and Russian academic editions (1957–2016) from the 1877 text. Every
printed word and punctuation mark has a permanent identifier, so any place, difference or reading can be cited,
counted and found on the scan, in this version and in later ones.

## The witnesses

| witness | edition | in this dataset |
|---|---|---|
| **1866** | *Русскій Вѣстникъ*, 1866, тт. 61–64, 66 (journal) | full text, page images, token ids, alignment |
| **1867** | Преступленіе и наказаніе, СПб., 1867, 2 vols. | full text, page images, token ids, alignment |
| **1870** | СПб., 1870, 1 vol. (two columns) | full text, page images, token ids, alignment |
| **1877** | СПб., 1877, 2 vols. | full text, page images, token ids; the text every other edition is compared with |
| **1926** | Полное собрание художественных произведений, т. 5, Л.: ГИЗ, 1926 | full text of the novel (not the editors' notes and table), page images, token ids, alignment |
| SS1957 | Собрание сочинений в 10 т., т. 5, М.: ГИХЛ, 1957 | word differences from 1877, with page and line (punctuation from 1.1) |
| LP1970 | «Литературные памятники», М.: Наука, 1970 | word differences from 1877, with page and line (punctuation from 1.1) |
| PSS1973 | Полное собрание сочинений в 30 т., т. 6, Л.: Наука, 1973 | word differences from 1877, with page and line (punctuation from 1.1) |
| SS1989 | Собрание сочинений в 15 т., т. 5, Л.: Наука, 1989 | word differences from 1877 (from a typed text; no scan) |
| PSS2016 | Полное собрание сочинений в 35 т., т. 6, 2016 | word differences from 1877, with page and line (punctuation from 1.1) |

The modern editions were transcribed and aligned with 1877 inside the project; only their differences from 1877
are published here, never their running text. 1877, the last lifetime edition and the basis of the modern
editions, is the text every other edition is compared with in `variants.tsv`. Details of each copy and scan are in
[witnesses.md](witnesses.md).

**Scope of 1.0.0.** The modern editions' differences in **words** are complete. Their differences in
**punctuation** are not yet published: in `variants.tsv` the scanned modern editions (SS1957, LP1970, PSS1973,
PSS2016) are `not compared` at punctuation places, as SS1989 (a typed text, no scan) always is. They follow in 1.1,
after the modern lines that carry such a difference have been read on their scans.

## Files

| file | rows | what it is |
|---|---|---|
| `tei/` |  | the TEI transcriptions (12 files; the 1866 wrapper includes the five journal volumes) |
| `tokens/` | 1866 221,455, 1867 218,179, 1870 218,020, 1877 217,952, 1926 222,124 | one token table per open edition |
| `token_changes.tsv` | 10 | every token id change between versions |
| `links.tsv` | 72,083 | the alignment: the differences in the ten pairs of the open editions |
| `variants.tsv` | 13,790 | every place where a lifetime edition or 1926 differs from 1877, and every word place where a modern edition does, all ten readings in one row |
| `classes.tsv` | 22,175 | the type of each change per step |
| `profiles.json` |  | the comparison rules and the run records |
| `conversion_rules.tsv` | 88 | the old/modern spelling and punctuation rules, with their basis |
| `images.tsv` | 2,779 | provenance and checksum of every page image |
| `witnesses.md` |  | the editions, the copies and the scans |
| `docs/` |  | conventions, tokenisation, typology, reading method |

Page images are not in this record: they are in the separate image record, one file per row of
`images.tsv`, named as its `file` column says. 1867's images are the original JPEG streams of the Russian State
Library's PDFs (pixel-identical to the images the line boxes were drawn on); the others are PNG.

The TEIs name 3 page images that do not exist (pages with no text lines): `1866/doc_2b5ec4ad9b03/page_0120.png`, `1866/doc_2daddd4b38cf/page_0077.png`, `1866/doc_3b275a63eed9/page_0261.png`.


### Columns

**`tokens/&lt;edition&gt;.tsv`** — One row per printed word, number or punctuation mark of one edition, in reading order; the join key of every other table. One file per open edition: tokens/1866.tsv, tokens/1867.tsv, tokens/1870.tsv, tokens/1877.tsv, tokens/1926.tsv.

| column | meaning |
|---|---|
| `id` | Permanent token id, e.g. 1877.I.z_page_120_l14.3 (edition, volume, line and position on the day it was assigned). Never reused; a moved token keeps it. Do not parse it for a location: use doc, zone and n. |
| `doc` | The TEI file (in tei/<edition>/) the token is in. |
| `seq` | Order of the token in the edition. |
| `zone` | The line (TEI zone id) the token stands on; a word broken across lines stands on the line where it begins. |
| `n` | Position of the token on its line. |
| `parts` | For a word broken across lines or pages: each fragment with its line, zone:fragment, separated by |. Empty otherwise. |
| `text` | The token as printed, character for character (pre-reform letters and stress marks kept). |
| `corr` | The corrected reading where the TEI marks a misprint (<choice><sic>/<corr>); empty otherwise. |
| `choice` | Id of the <choice> a corrected token belongs to; empty otherwise. |
| `kind` | word, num (number) or punct (punctuation). |
| `layer` | Where the token stands: body text, heading, note, and other furniture; only body tokens are aligned. |
| `part` | Id of the part the token is in. |
| `chapter` | Id of the chapter the token is in. |
| `p` | Id of the paragraph the token is in; a paragraph boundary is where the id changes. |
| `l` | Id of the verse line the token is in, if any. |
| `note` | Id of the footnote the token is in, if any. |
| `note_anchor` | The footnote whose mark stands after this token, if any. |
| `italic` | 1 if printed in italics. |
| `supplied` | 1 if supplied by the transcription (not printed). |
| `unclear` | 1 if the print is doubtful (damaged or faint type). |
| `modern` | Lifetime editions only: the token in modern spelling under the fixed conversion (1918 reform, 1956 single-word rules; never ё). |
| `modern_rules` | Lifetime editions only: the conversion rules that produced `modern`, space-separated (see conversion_rules.tsv). |

**`token_changes.tsv`** — Every change of a token id between versions of the dataset, for the open editions.

| column | meaning |
|---|---|
| `edition` | The edition. |
| `release` | The dataset version in which the change was made (0 = the first assignment of ids, before release 1.0). |
| `id` | The token id concerned. |
| `change` | What happened: added, retired, moved, text changed, and the like. |
| `old` | The value before. |
| `new` | The value after. |
| `successors` | For a retired id: the id(s) that replace it. |
| `reason` | Why, where recorded. |

**`links.tsv`** — The alignment of the ten pairs of open editions: one row per difference (replace, insert, delete) as token-id spans in both editions. Matching stretches are not listed: they are the gaps between the rows. Each pair is compared under its profile (profiles.json).

| column | meaning |
|---|---|
| `a` | The earlier edition of the pair. |
| `b` | The later edition of the pair. |
| `op` | replace (span for span; no word-for-word correspondence inside is claimed), insert (only in b), delete (only in a). |
| `a_from` | First token id of the span in a; empty for an insert. |
| `a_to` | Last token id of the span in a; empty for an insert. |
| `a_after` | For an insert: the token of a after which the b span stands. |
| `a_before` | For an insert: the token of a before which the b span stands. |
| `b_from` | First token id of the span in b; empty for a delete. |
| `b_to` | Last token id of the span in b; empty for a delete. |
| `b_after` | For a delete: the token of b after which the a span stood. |
| `b_before` | For a delete: the token of b before which the a span stood. |

**`variants.tsv`** — One row per place where any edition differs from 1877 under its comparison profile, with every edition's reading. Which editions agree is visible in the row; the table records agreement, never a source. Release 1.0 does not compare the modern editions' punctuation: a punctuation place where only a modern edition differs is not listed, and their punctuation cells are `not compared`.

| column | meaning |
|---|---|
| `ref` | The place's citation: its span in 1877 as two token ids joined by `..` (both ids alike for one token). |
| `from` | First 1877 token of the place; empty for a point between two tokens. |
| `to` | Last 1877 token of the place; empty for a point. |
| `after` | For a point (a reading absent from 1877): the 1877 token before it. |
| `before` | For a point: the 1877 token after it. |
| `partner` | For a transposition: the ref of the place the words were moved to or from. |
| `kind` | words or punctuation: what differs at the place. |
| `chapter` | The 1877 chapter of the place. |
| `1866` | The reading of 1866 at the place, as printed, or `absent`. |
| `1867` | The reading of 1867 at the place, as printed, or `absent`. |
| `1870` | The reading of 1870 at the place, as printed, or `absent`. |
| `1877` | The reading of 1877 at the place, as printed (empty for a point). |
| `1926` | The reading of 1926 at the place, as printed; `absent` where it prints nothing; `not compared` where it was not compared (SS1989 on punctuation; in release 1.0 also the scanned modern editions on punctuation places). |
| `1926 line` | Where the reading stands in 1926: page and line (SS1989: paragraph, ¶N). |
| `1926 status` | present, absent or not compared. |
| `1926 read` | How the reading was obtained: scan (read on that edition's scan), not read (taken from OCR without being looked at), typed text (SS1989, no scan). |
| `SS1957` | The reading of SS1957 at the place, as printed; `absent` where it prints nothing; `not compared` where it was not compared (SS1989 on punctuation; in release 1.0 also the scanned modern editions on punctuation places). |
| `SS1957 line` | Where the reading stands in SS1957: page and line (SS1989: paragraph, ¶N). |
| `SS1957 status` | present, absent or not compared. |
| `SS1957 read` | How the reading was obtained: scan (read on that edition's scan), not read (taken from OCR without being looked at), typed text (SS1989, no scan). |
| `LP1970` | The reading of LP1970 at the place, as printed; `absent` where it prints nothing; `not compared` where it was not compared (SS1989 on punctuation; in release 1.0 also the scanned modern editions on punctuation places). |
| `LP1970 line` | Where the reading stands in LP1970: page and line (SS1989: paragraph, ¶N). |
| `LP1970 status` | present, absent or not compared. |
| `LP1970 read` | How the reading was obtained: scan (read on that edition's scan), not read (taken from OCR without being looked at), typed text (SS1989, no scan). |
| `PSS1973` | The reading of PSS1973 at the place, as printed; `absent` where it prints nothing; `not compared` where it was not compared (SS1989 on punctuation; in release 1.0 also the scanned modern editions on punctuation places). |
| `PSS1973 line` | Where the reading stands in PSS1973: page and line (SS1989: paragraph, ¶N). |
| `PSS1973 status` | present, absent or not compared. |
| `PSS1973 read` | How the reading was obtained: scan (read on that edition's scan), not read (taken from OCR without being looked at), typed text (SS1989, no scan). |
| `SS1989` | The reading of SS1989 at the place, as printed; `absent` where it prints nothing; `not compared` where it was not compared (SS1989 on punctuation; in release 1.0 also the scanned modern editions on punctuation places). |
| `SS1989 line` | Where the reading stands in SS1989: page and line (SS1989: paragraph, ¶N). |
| `SS1989 status` | present, absent or not compared. |
| `SS1989 read` | How the reading was obtained: scan (read on that edition's scan), not read (taken from OCR without being looked at), typed text (SS1989, no scan). |
| `PSS2016` | The reading of PSS2016 at the place, as printed; `absent` where it prints nothing; `not compared` where it was not compared (SS1989 on punctuation; in release 1.0 also the scanned modern editions on punctuation places). |
| `PSS2016 line` | Where the reading stands in PSS2016: page and line (SS1989: paragraph, ¶N). |
| `PSS2016 status` | present, absent or not compared. |
| `PSS2016 read` | How the reading was obtained: scan (read on that edition's scan), not read (taken from OCR without being looked at), typed text (SS1989, no scan). |

**`classes.tsv`** — The type of each change per step (1866→1867, 1867→1870, 1867→1877, 1877→each later edition), in the variant typology (docs/typology.md).

| column | meaning |
|---|---|
| `ref` | The place (variants.tsv ref). |
| `step` | The two editions compared, e.g. 1866→1867. |
| `operation` | Facet A: addition, omission, substitution, transposition, complex. |
| `level` | Facet B: what kind of difference (for substitutions), e.g. lexical, form, function words, spelling, punctuation. |
| `subtags` | Finer tags of the level, space-separated. |
| `origin` | Facet C: how the transition came about as far as the evidence shows (revision, misprint, editorial normalisation with the editions that agree, …). |
| `cert` | certain or uncertain. |
| `typology` | The typology version (1.0). |

**`conversion_rules.tsv`** — The spelling and punctuation rules that relate the old and the modern spelling, one row per rule and edition, with their basis.

| column | meaning |
|---|---|
| `rule` | The rule tag (as in tokens' modern_rules). |
| `basis` | official (1918 reform or 1956 rules), documented (the edition's stated policy), decision (a per-form decision of this project) or inferred (from counts). |
| `reference` | Where the rule is stated. |
| `does` | What the rule does. |
| `edition` | The edition. |
| `tokens` | How many tokens of that edition the rule applies to. |
| `example` | An example. |

**`images.tsv`** — One row per page image a TEI points to: where it comes from, its checksum and the page it shows. The images are in the separate image record.

| column | meaning |
|---|---|
| `edition` | The edition. |
| `doc` | The TEI file the image belongs to. |
| `url` | The image as the TEI's <graphic url> names it. |
| `file` | The file in the image record. |
| `sha256` | SHA-256 of that file. |
| `holder` | The library that holds the copy scanned. |
| `shelfmark` | The copy's shelfmark (or a placeholder saying why it is not given yet). |
| `record_id` | Catalogue or scan ids, type:value. |
| `record_link` | The public record of the copy or scan (or a placeholder). |
| `source_pdf` | The PDF the image was taken from. |
| `source_pdf_sha256` | SHA-256 of that PDF. |
| `pdf_page` | The PDF page. |
| `side` | L or R for half of a two-page spread; whole otherwise. |
| `download_date` | When the PDF was downloaded or ordered. |
| `width` | Width in pixels. |
| `height` | Height in pixels. |
| `printed_page` | The printed page number as the TEI gives it; `not encoded` where the TEI gives none. |
| `terms` | The terms of the image. |


## How to use it

- **Where is this word on the page?** Its row in `tokens/<edition>.tsv` gives `doc` (the TEI file) and `zone` (the
  line); in the TEI, the zone gives the line's box on the page image, and the `<surface>` the image (`images.tsv`
  maps the TEI's `url` to the published file).
- **What changed between two editions?** `links.tsv`, rows with `a` and `b` the two editions. With pandas:

  ```python
  import pandas as pd
  links = pd.read_csv("links.tsv", sep="\t", dtype=str, keep_default_na=False, quoting=3)
  print(links[(links.a == "1866") & (links.b == "1867")].op.value_counts())
  ```

- **A chapter of two editions side by side.** Read both token tables in `seq` order (`layer == "body"`); the rows
  of `links.tsv` for the pair mark the spans that differ, and everything between them matches.
- **Where else is a reading printed?** `variants.tsv`: one row per place, every edition's reading in its column.
  The row shows which editions agree; it does not say that one took the reading from another.
- **What kind of change is it?** `classes.tsv`, by `ref` and `step`, in the typology of
  [docs/typology.md](docs/typology.md).
- **Count under another definition.** Start from `links.tsv` and the token tables; `profiles.json` states exactly
  what our comparison treated as equal.

Read the tables as tab-separated text without quoting (`quoting=3` in pandas, `quote = ""` in R): a cell may hold
a quotation mark.

## Identifiers and citation

- A token is cited by its id (`1877.I.z_page_120_l14.3`). Ids are permanent: a corrected version never reuses or
  removes one without listing it in `token_changes.tsv`. **Never parse an id for a location**: it is the token's
  address on the day it was assigned; the `doc`, `zone` and `n` columns say where it is now.
- A place is cited by its `ref` in `variants.tsv` (two 1877 token ids joined by `..`) and the version DOI.
- The dataset: see [CITATION.cff](CITATION.cff).

## How reliable it is

- Every line of the four lifetime editions has been copied blind from its scan at least once; differences were read
  again and settled on the scan.
- 1926 was not read in full. 4,616 of its about 20,500 lines were copied blind from the scan: every line that
  differs from 1867 by more than the edition's house style, every line at a place where the lifetime editions
  differ in words, and every line that equals neither our 1867 nor both LP1970 and PSS1973. Each other line equals
  our scan-read 1867 or both LP1970 and PSS1973 in words, capitals, word division and punctuation; its readings are
  marked `not read`.
- Every reading of a later edition says whether it was read on that edition's scan (`scan`), taken from OCR without
  being looked at (`not read`), or taken from a typed text (`typed text`, SS1989).
- No cell is empty: a reading is present, `absent` or `not compared`.
- Every count can be traced to its comparison rules and run (`profiles.json`).
- The individual readings and verdicts are kept in the project, not published.

The transcription conventions are in [docs/conventions.md](docs/conventions.md), the tokenisation in
[docs/tokenisation.md](docs/tokenisation.md), the reading method in [docs/reading_method.md](docs/reading_method.md).

## Pending provenance

These fields are not yet known; the files say why in place of a value, and a later version fills them in.

- `doc_2b5ec4ad9b03.xml`, record link: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_2b5ec4ad9b03.xml`, shelfmark: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_2daddd4b38cf.xml`, record link: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_2daddd4b38cf.xml`, shelfmark: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_3b275a63eed9.xml`, record link: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_3b275a63eed9.xml`, shelfmark: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_44a42afa8269.xml`, record link: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_44a42afa8269.xml`, shelfmark: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_4e2529ad88a1.xml`, record link: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_4e2529ad88a1.xml`, shelfmark: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_5875caefa0ec.xml`, record link: no public record yet (scan made to RSL order no. 2077244)
- `doc_677545b99ec0.xml`, record link: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_677545b99ec0.xml`, shelfmark: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_795f60a73c4c.xml`, record link: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_795f60a73c4c.xml`, shelfmark: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_868acd5cf649.xml`, shelfmark: to be added (not given with the Google Books scan)
- `doc_961ea06967f6.xml`, record id: not found on Google Books (2026-12-08)
- `doc_961ea06967f6.xml`, record link: not found on Google Books (2026-12-08)
- `doc_961ea06967f6.xml`, shelfmark: to be added (not given with the Google Books scan)
- `doc_df7051ce60b4.xml`, record link: to be added (the RSL catalogue was unavailable on 2026-12-08)
- `doc_df7051ce60b4.xml`, shelfmark: to be added (the RSL catalogue was unavailable on 2026-12-08)

## Versions

Each release is archived with its own DOI. A patch (1.0.x) follows a completed batch of corrections, a minor
version (1.x) adds data (the modern punctuation in 1.1; a new witness; a new column), a major version would change
the meaning of an id, column or definition. [CHANGELOG.md](CHANGELOG.md) lists every id change and every place
added, withdrawn or re-cut.

## Licence

Our transcriptions, tables and documentation: [CC BY 4.0](LICENSE). The texts are in the public domain. The page
images: the terms in `images.tsv`.

Maria Levchenko, University of Bologna (ORCID [0009-0008-2649-0729](https://orcid.org/0009-0008-2649-0729)).
