# Tokenisation and token ids

## What a token is

A token is one printed word, one numeral or one punctuation mark. The token tables in [`../tokens/`](../tokens/) (one file per edition: 1866, 1867, 1870, 1877, 1926) list every token in reading order. Every other table of the dataset joins on the token id.

- A numeral is one token (`kind` = `num`), however many digits it has.
- A word broken across a line end is one token. Its `parts` column lists the line pieces.
- Where the TEI marks a misprint (`<choice><sic>/<corr>`), `text` is the printed word and `corr` the corrected reading. See [conventions](conventions.md), section 3.
- A quotation mark inside a word that is broken across lines is moved to after the word.

## Columns

| column | meaning |
|---|---|
| `id` | permanent token id, e.g. `1877.I.z_page_120_l14.3` |
| `doc` | the TEI file the token is in (zone ids repeat across files, so a zone is read together with `doc`) |
| `seq` | order of the token in the edition |
| `zone`, `n` | the line (TEI zone id) the token stands on now, and its position on that line; a word broken across lines stands on the line where it begins |
| `parts` | for a word broken across lines or pages: each fragment with its line, `zone:fragment`, separated by `\|`, e.g. `z_page_11_l18:трид-\|z_page_11_l19:цать`; empty otherwise |
| `text` | the token as printed, character for character (pre-reform letters and stress marks kept) |
| `corr` | the corrected reading where the TEI marks a misprint; empty otherwise (also empty where the correction is to delete the token) |
| `choice` | the id of the first token of the `<choice>` the token belongs to; empty otherwise |
| `kind` | `word`, `num` (number) or `punct` (punctuation) |
| `layer` | where the token stands: `body`, `head` (heading) or `note` (footnote); only body tokens are aligned |
| `part`, `chapter`, `p`, `l`, `note` | the id of the part, chapter, paragraph, verse line and footnote the token is in; a boundary is where the id changes |
| `note_anchor` | the footnote whose mark stands after this token |
| `italic`, `supplied`, `unclear` | flags from the TEI: printed in italics; supplied by the transcription (not printed); print doubtful (damaged or faint type) |
| `modern`, `modern_rules` | lifetime editions only: the token in modern spelling under the fixed conversion, and the conversion rules that changed it. For a punctuation mark or a number `modern` equals `text`. `modern` is made from `text`, not from `corr` |

## Reading the corrected text

Use `choice` and `corr` together:

- a token whose `choice` is its own id reads its `corr`;
- a token whose `choice` names another token is left out;
- a token with no `choice` reads `text`.

A misprint printed as several tokens therefore reads once. An empty `corr` on a token whose `choice` is its own id means: delete. The one place where the print omits a word (1866, vol. 63, «— вы вѣрите?» for «— А вы вѣрите?») has no row of its own: the omitted word is in the `corr` of the next token, so «вы» has `corr` «А вы».

## Ids

An id has the form `<edition>[.<file>].<zone>.<n><suffix>`, for example `1877.I.z_page_120_l14.3`: edition, volume, line, and the position on that line on the day the id was assigned. A token added later gets a suffix appended to the id of the token before it: letters after a digit (`3a` … `3z`, `3aa` …), digits after a letter (`3a1`, `3a2` …). The suffixes have no limit. Before the first token the base is `<edition>[.<file>].0`.

**Never parse an id for a location.** An id is permanent: it never changes and is never reused. If a correction moves a token to another line, the token keeps its id, and `zone` and `n` change. To find where a token is, read `doc`, `zone` and `n`.

Every later change of an id is listed in [`../token_changes.tsv`](../token_changes.tsv), so a retired id can be traced there. The columns of that file are `edition release id change old new successors reason`. The tables as first published (release 0) added no rows to it.

## What the alignment compares

[`../links.tsv`](../links.tsv) records, for each pair of editions, the differences between their body tokens. [`../profiles.json`](../profiles.json) states the comparison rules in machine-readable form. This is what it says.

**Common to all pairs**

- Only body-layer tokens are compared. Headings, notes, running heads, signatures and bylines, and running quotation marks are not body tokens.
- The comparison key of a token: for a word, its text normalised for comparison; for punctuation, the mark in its canonical form; for a number, its text.
- The tokens of two editions are aligned chapter by chapter with a sequence-matching algorithm (Python `difflib.SequenceMatcher`, autojunk off). For the 1866 journal the alignment is per journal chapter.
- A record is one difference. Its kinds are `replace` (one stretch for another, with no word-for-word correspondence claimed inside it), `insert` and `delete`.
- Touching differences are one record. An equal stretch of at most 3 tokens next to a difference with a side of at least 20 tokens is part of that record, so that a long cut or rewriting is one record and is not split at chance matches of «и», «ему». Equal stretches are not stored.

**The three profiles**

| profile | pairs | what is compared | same if | differences are |
|---|---|---|---|---|
| `lifetime-surface` | two lifetime editions (1866, 1867, 1870, 1877) | the text as printed (the printed side, never `corr`) | the text is equal after grave U+0300 is replaced by acute U+0301 | words, spelling, capitals, punctuation |
| `old-modern` | a lifetime edition with 1926 or a modern edition | the lifetime token's modern form against the later token's text | equal after removing stress marks U+0300, U+0301 and folding ё → е, Ё → Е | words, capitals, punctuation, and the editions' own spelling habits |
| `modern-modern` | two of 1926 and the modern editions | text against text | equal after removing stress marks U+0300, U+0301 and folding ё → е, Ё → Е | words, capitals, punctuation, spelling |

In the `old-modern` profile, which differences are an edition's house style and which are variants is decided afterwards, by the conversion rules (`modern_rules` in the token tables).
