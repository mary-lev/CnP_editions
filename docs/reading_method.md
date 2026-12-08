# How the texts were read and verified

## The principle

**The page image decides.** A transcription is correct where it matches the scan, and nowhere else. Agreement between two transcriptions verifies nothing by itself. A disagreement between editions or transcriptions is only a candidate, to be read on the scan.

## The method

1. **Compare** a transcription with another text of the same or a neighbouring printing.
2. **Treat every disagreement as a candidate.** It may be (A) an error in our transcription, (B) a real misprint of the print that the other text normalised, (C) an error of the other text, or (D) an artefact of the alignment. Software produces the list of candidates and the pointer to the page image. It does not decide.
3. **Read each candidate on the scan.** The line is cropped with the line above and below it, and shown with a label. The reader zooms where ъ/ь, accents or dots are at stake, and views the whole page when the crop is ambiguous.
4. **Read blind where possible.** The reader sees an item number, not the expected reading. Editions are on separate sheets. Verdicts are computed from the transcription, not judged.
5. **Re-read machine calls.** Every flagged item and every positive found by an automatic check is re-read on a close crop. Such verdicts are not taken on trust.
6. **Apply corrections by script, with a guard.** Each script changes only the planned tokens, inside the printed line, and refuses to write if the reading text changes in any other way. After a rebuild, the check is that exactly the planned units changed.
7. **Keep readings in tracked tables**, keyed by line, word and occurrence, so that they survive rebuilds.
8. **Read the marks too.** An editorial mark in the TEI (`<sic>`, a hyphen between words) is a claim about the page like any reading, and is read on the scan. When all 214 marked misprints of the four lifetime TEIs were read in this way, 162 stayed marked; 41 were typographic defects, 6 were not misprints at all, and 5 were correct as printed (see [conventions](conventions.md), section 3).

## What a check cannot see

- **A shared error is invisible in a comparison.** If two transcriptions share an error, they agree. A transcription that had taken readings over from another one would agree with it at those places. Only the scan shows such errors.
- **The route of a check sets its blind spot.** An edition checked only against its neighbour leaves unread the places where it agrees with that neighbour against a third edition.
- **A dropped short word** leaves valid XML, intact zone links and a normal token count. Only reading finds it.
- **Order.** A restored passage can sit in the wrong place while every other check passes. The reading order (page, then line) is therefore checked to never decrease.
- **The tools themselves** can fail: a cropping tool can return no crop, or the wrong page.
- **Text that all editions agree on** is not checked by comparison.
- **A mark is not a finding.** A transcriber can mark a misprint that the page does not have, or read a speck as a hyphen between words. Only the scan shows it.

## Rules kept

- "Cannot verify" is a finding, not a skip.
- A class of places is not accepted from a sample. Frequent, systematic-looking forms can hide genuine ones next to them, so every row is read.
- There is no blanket rule for a class of print defect either. In hand-set type a whole wrong letter is usually a wrong sort (a misprint) and a letter that did not print a defect, but each place was judged on the scan.
- An extrapolation rests on its items being right. A pattern is not reported as a verdict before every row is checked.
- A fix is verified to have landed.
- A passage is never restored from another transcription without line-matching to the scan.
- A raw OCR text is a useful second opinion.

## How reliable it is

- Every line of the four lifetime editions has been copied blind from its scan at least once. Differences were read again and settled on the scan.
- 1926 was not read in full. 4,616 of its about 20,500 lines were copied blind from the scan: every line that differs from 1867 by more than the edition's house style, every line at a place where the lifetime editions differ in words, and every line that equals neither our scan-read 1867 nor both LP1970 and PSS1973. Each other line equals our scan-read 1867 or both LP1970 and PSS1973 in words, capitals, word division and punctuation. Its readings are marked `not read`.
- The individual readings and verdicts are kept in the project and are not published. This document describes the method; the records themselves are not part of the dataset.
- Every modern-edition reading says whether it was read on that edition's scan, taken from OCR without being looked at, or taken from a typed text (SS1989).
- No cell is empty: a reading is `present`, `absent` or `not compared`.
- Every number can be traced to its comparison rules and run. See [tokenisation](tokenisation.md) and [`../profiles.json`](../profiles.json).
- The page images behind the readings are listed in [`../images.tsv`](../images.tsv).
