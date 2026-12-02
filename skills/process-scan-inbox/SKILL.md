---
name: process-scan-inbox
description: Process newly scanned paper documents and downloaded digital PDFs into verified OneDrive sources and knowledge updates.
disable-model-invocation: true
compatibility: macOS with the personal OneDrive document pipeline and its local Python environment.
---

# Process scan inbox

Turn scan batches and digital documents into verified sources, useful knowledge, and surfaced actions. Preserve paper and immutable raw bytes.

Thomas only scans. Ask him only what the pipeline cannot settle: sidedness and sheet count are detected, every page is reviewed by a cheap vision model, and documents that pass the confidence rule in Step 4 are filed without asking. He checks the result afterwards on the spot-check Page (Step 5). He approved sending page images and OCR text to the cheap cloud model tier for this review (02.12.2026).

## 1. Locate the workflow

Use the current or ancestor directory containing `NEXT_SESSION.md` and `Dokumente/SCANNEN.md` as `<root>`. Otherwise try `~/Library/CloudStorage/OneDrive-Personal`; stop if those files are absent.

Read completely:

- `<root>/NEXT_SESSION.md`;
- `<root>/Dokumente/SCANNEN.md`;
- `<root>/Dokumente/WIKI_SCHEMA.md`;
- `<root>/Dokumente/_agent/document_pipeline/README.md`;
- the nearest `AGENTS.md` for each destination later touched.

These files and the commands they name are the source of truth. Apply their ingest, error, privacy, citation, indexing, and contract rules in full instead of restating them here.

Complete when the inbox, calibrated profile, batch archive, local work directory, and current knowledge state are known.

## 2. Select and preserve batches

Read the production inbox path from `SCANNEN.md`. List PDFs directly under it; a filename in the invocation narrows the selection. A file or folder path outside the inbox in the invocation selects digital inputs instead (Step 2a); a folder includes its PDFs recursively. An inbox PDF with a text layer on every page is a digital input too, because the Kyocera never produces one. Also list archive bundles lacking `disposition.json`, even when their original inbox file is absent.

Run `scan_batch.py detect <inbox> --archive-dir ../scan-batches`. It returns groups: `digital` (Step 2a), `staged` (inputs already in an archive bundle, grouped by `batch_id` with the `capture` mode and `sheets` from its stage manifest: skip it if that bundle has a valid disposition, otherwise resume it once with that capture; it never pairs with a newer scan), `one-sided`, `two-sided` (front pass first, `sheets` = pages per pass), and `wait` (a lone scan younger than 3 minutes that may still get its back pass: wait until it is older, then run `detect` again). A staged single input has `capture` null, because one PDF may be a one-sided stack or a combined two-pass scan: take `passes` and `sheets` from the work directory's `raw.pdf.inspect.json` when its `raw_sha256` matches, otherwise treat it like a new single scan. A group with `pair_candidates` (new or staged) sits within 15 minutes of scans one or two pages longer or shorter: it may be a front/back pair that lost a sheet. Render every listed candidate with `thumbs` into `<work-dir>/spotcheck/candidate-thumbs/<n>` and give those pages to the page review too, asking whether the scan interleaves with any of them (backs without their own sender, numbering that alternates between them). Process it one-sided only when the review rules that out; otherwise, or when unclear, stop and ask instead of filing. Do not ask the human for sidedness or sheet count otherwise.

A single scan can also hold a whole two-sided stack: fronts, then the turned stack's backs in reverse order (the Kyocera's Continuous Scan does this). The page review shows it: page `N+k` of a `2N`-page scan continues page `N+1−k` (a "Seite 2 von 2" on the last page belongs to page 1), and printed numbering alternates between the halves. Then move the one-sided derivatives in the work directory into `one-sided-attempt/`, re-run `inspect --passes 2 --sheets N` and `collate` with the profile, OCR and render again, and review the collated pages. Its blank backs belong to one-sided sheets of an unsorted stack, not to a misfeed, once the content backs align with their fronts: list them under the split plan's `blank_pages` so filed PDFs leave them out (Thomas, 02.12.2026; the archived raw scan keeps every page). Thomas keeps Continuous Scan on, so this one-file form is the normal two-sided case. An odd page count in this form (e.g. 57 pages: 28 fronts, an extra blank page between the halves, 28 backs at `58−k`) cannot be collated without dropping a scanned page: run the duplicate check on the fronts with their content backs, then ask whether to reject the batch or rescan (Thomas rejected an all-duplicate one on 02.12.2026).

Hash inbox PDFs and inspect their content-addressed archive directories. A valid disposition defined by the pipeline README is terminal and skipped unless the user explicitly requests correction. Every missing archive or archive without a disposition is new or resumable.

Paper is sorted by sidedness before scanning; a sheet whose back holds only boilerplate (privacy notice, terms) counts as one-sided. A one-sided stack arrives as one inbox PDF and is the normal case. A double-sided stack arrives as two inbox PDFs that `detect` pairs; stage both in one `stage` call with the front pass first. Stage a single input for a one-sided batch or an already-combined two-pass PDF.

Run the existing `stage` command only on inbox inputs. Staging is idempotent; use its reported batch ID and local work directory. For an archive-only resumable batch, verify `raw.pdf.original` against the archived manifest, then byte-copy it to a missing local `raw.pdf`; do not stage the archive copy or rewrite archive metadata. Leave inbox files unchanged.

Prefer new batches, then resumable batches oldest first. Carry one batch through Steps 3–5 to a terminal disposition before starting the next. When no new or resumable batch exists, ask whether the human wants to scan one now. If not, report that no work is pending. If so, walk them through scanner-preparation instructions 1–5 under **Routine pro Batch** in `SCANNEN.md` instead of paraphrasing them, requiring the calibration procedure first if the profile is pending. Wait for confirmation that scanning finished, then repeat discovery once. If no new inbox hash appears, report the production inbox path and stop for scanner-target troubleshooting instead of repeating the walkthrough.

Complete when every selected input is immutable and each batch is either selected for work or has a valid terminal disposition.

## 2a. Digital inputs

A digital PDF is already one document with its own text, so it skips staging, OCR, and splitting; `SCANNEN.md` **Digitale Eingänge** is the source of truth.

- Hash each input and look its SHA-256 up in `_agent/library-index.jsonl`. Also compare it byte for byte with any file at the destination path you would propose. A byte-identical copy already filed is a duplicate: report it and file nothing.
- An input lacking text on any page goes through Steps 2–5 as a one-sided scan batch.
- Otherwise read its text and propose one filename and an existing destination folder per input. Keep the sender's systematic filename where the destination folder already uses that scheme; otherwise use `JJJJ-MM-TT_Absender_Dokumentart.pdf`. Send every proposal in one message, as in Step 4. When an input mirrors an existing folder tree whose filenames already match, its matching path is the proposal and needs no confirmation.
- File the unchanged bytes with a temporary sibling, `cmp`, and an atomic no-overwrite rename. The index derives `doc-<sha12>` from those bytes, so never rewrite, re-OCR, or stamp a digital source.
- Then apply Step 5 from its integration paragraph onward. Digital inputs have no batch and no disposition: a filed copy in the index makes reruns idempotent.
- Once every input from a selected folder or file has a byte-identical filed copy, filed now or before, delete the inputs automatically, wherever they are. Then remove the folder if it holds nothing but `.DS_Store`, unless it is the production inbox: the scanner's SMB share points at that folder and vanishes with it. Keep any input that is unfiled, unresolved, or mismatched, and report it.

## 3. Establish capture mode

An ordinary duplex batch requires a verified calibrated profile. If the profile is pending, do not treat an ordinary document batch as calibration: guide and process the dedicated printed calibration sheets exactly as the canonical docs require, record `calibration` only for that calibration batch, then continue with the ordinary batch. When the invocation names calibration, verify that the selected input is the dedicated calibration scan before running it. One-sided ordinary batches do not require calibration.

Capture mode and sheet count come from `detect`; an invocation argument such as `one-sided` or `duplex 12 sheets` overrides them when exactly one batch is selected.

A one-sided batch uses `--passes 1`, `--sheets <pages>` and `normalize-one-sided`. A two-pass batch uses `--sheets <pages per pass>`. Equal pass counts cannot rule out a double feed that dropped the same sheet in both passes; Thomas accepted that risk (02.12.2026) in exchange for the page review's continuity check in Step 4, which must flag a break in page numbering or running text. Never infer sidedness from an odd/even page count.

In a sorted double-sided batch every back carries content, so a blank page in the back pass indicates a misfeed: stop and resolve it instead of processing.

Resume from the first missing or invalid derived artifact. Reuse an existing artifact only when its manifest and input hashes verify. When the same immutable raw input must be deterministically re-derived, `--force` is allowed only for overwrite refusal; use a new, not-yet-created split output directory because split has no force mode. Never force a substantive guard, use `--allow-duplicate-warning`, or continue after an uncalibrated profile, duplicate-pass warning, stale inspection, invalid partition, or raw-input error.

A tool error or misstated mode/sheet count is resumable and never terminal. Record `incomplete` only after physical-paper confirmation that pages are missing. Record `rejected` only after verified raw-content evidence makes that scan unusable. Atomically record any verified `incomplete`, `calibration`, or `rejected` disposition defined by the pipeline README before stopping.

Complete when the ordered batch, physical-sheet count, and ordered-to-raw page mapping are verified, or a terminal non-processable disposition is recorded.

## 4. OCR and propose boundaries

OCR the ordered batch once with the existing local command, then render page images with `scan_batch.py thumbs <collated.pdf> --output-dir <work-dir>/spotcheck/thumbs`.

Page review: launch one background `subagent` per batch, or per 20 pages for a longer batch (give each later chunk its preceding page too, for continuity), with `cognitiveRole: routine` (the cheap model tier). Give it the image paths, the OCR sidecar, and this output contract: a JSON array with one object per page — `page`, `sender`, `recipient`, `date` (ISO), `type`, `indicator` (printed page marker such as "1/2" or null), `continues_previous` (`yes`/`no`/`unsure`), `blank`, `rotated`, `legible`, `defects` (clipping, misfeed, stray page), `evidence` (one line). Children cannot write outside their checkout, so the child returns the array in a fenced `json` block of its answer and writes no file. Save it as `<work-dir>/page-review.json` only when it holds exactly one valid object for each page 1..N (no missing, duplicate or out-of-range page numbers); otherwise run the review once more, and if it is still incomplete, every document containing an unreviewed page is unsure. Check its "missing page" claims against the indicators it reported itself: a page out of order is not missing. For a two-sided batch, a back that does not continue its front (wrong sender, broken numbering) means a mispaired or misfed batch: stop and ask instead of splitting.

From the review, the OCR text and the source index, propose boundaries, filenames and existing destination folders. A document is **sure**, and is filed without asking, only when all hold: every page boundary is unambiguous (`continues_previous` never `unsure`); the document is complete — where pages carry indicators, its first page is 1 and its last is the stated total with no gap, and no last page announces a continuation ("Fortsetzung siehe Seite 2") unless that sender's document type was filed before with the `_S1` suffix because Thomas skips its boilerplate back, in which case it is filed the same way; exactly one existing destination folder fits, by account or contract number where the sender has several folders, and it already holds documents from the same sender or of the same kind (competing plausible folders make it unsure); the duplicate check is conclusive (byte- or content-identical existing source, or none); no page shows defects, blankness or illegibility; and the filename follows the folder's existing scheme or `JJJJ-MM-TT_Absender_Dokumentart.pdf`. Everything else is **unsure**.

Apply the duplicate-source and naming rules from `SCANNEN.md`. For template documents such as bank tax certificates, wording matches across years (85–90 % for different years), so decide duplicates by the year and the money amounts instead. Every retained document, including a duplicate, receives a confirmed page range so the split plan remains a complete partition. Mark the complete existing source identifier and path that a content duplicate matches; split mixed batches mechanically but do not file their duplicate outputs. After boundary confirmation, when every document in a batch duplicates complete existing sources, still run `split` with the confirmed plan into the work directory (so a later correction has the range's output), then atomically record a `duplicate` disposition without filing any of it. For new sources, propose filenames and existing destination folders. Keep unresolved destinations explicit.

When every document is sure, the proposals are the confirmed plan. Otherwise ask about the unsure documents only, in one `ask_user` set that names each one's pages, the proposal and what is unclear; sure documents in the same batch wait for that answer, because the split plan covers the whole batch. Never drop a scanned page other than the verified blank backs of a combined two-sided scan (Step 2): any other blank page is evidence, not waste. Until the plan is complete leave the batch resumable without a terminal disposition.

Complete when the ranges partition every scanned page exactly and every document has a sure or confirmed destination.

## 5. Split, integrate, verify

Reuse a verified existing split manifest or apply the confirmed plan to a new, not-yet-created split output directory. File each non-duplicate searchable PDF without changing its generated `doc-…` identity.

Resolve an existing destination path by comparing the split-manifest identifier with that file's XMP identifier. Equal identifiers mean this batch already placed the same source: continue the missing knowledge/index verification and finish as `filed`. Different identifiers mean a genuine filename collision: ask the human for a distinguishing destination filename. Never overwrite, silently rename, or infer content duplication from a path collision.

Apply every relevant Ingest step in `WIKI_SCHEMA.md` and every destination-specific rule, including all of their citation, index/log, and synchronized-state completion conditions. Evidence-only documents receive no speculative summary.

Then run the existing index rebuild and wiki lint. Verify:

- every filed PDF is structurally readable and searchable;
- the ordered-to-raw mapping and split manifest agree;
- each XMP `doc-…` identifier matches its split manifest;
- affected agent-state paths and hashes match current files;
- `TODO.md` satisfies the current-action and `todo-id` reconciliation rules in `WIKI_SCHEMA.md` for every deadline or urgent action affected by the ingest;
- lint has no new broken links, unindexed knowledge pages, malformed log entries, or read errors.

Write `<work-dir>/spotcheck/run.json` in the shape `spotcheck.py` documents, with `sure` and a one-line `note` per document (why it went there, or what was unclear), run `spotcheck.py <run.json> --page-dir <work-dir>/spotcheck`, and open the Page with the `atelier` tool. Do this for every batch that reaches `filed` or `duplicate`, including a duplicate-only batch from Step 4, listing duplicates with status `duplicate` and ranges Thomas chose not to file (e.g. letters with login data) with status `unfiled`; name those ranges in the disposition reason. Then map the batch to its paper folder in `_agent/scan-folders.json`, run `scan_overview.py` and `update` its overview Page.

A "Korrigieren" answer with its note is Thomas's explicit correction. If it says a row marked `duplicate` is a new document, leave the matched existing source and every reference to it untouched: file that range's split output from the batch's split directory (re-run `split` with the confirmed plan into a new directory if it is missing) as a new source, ingesting it like any new source (Step 5 rules, asking for the folder unless it is sure); add it to `disposition.json` (status `filed` when it was `duplicate`) and remove it from the reason's duplicate list. Otherwise move or rename the filed source without changing its bytes, with the no-overwrite rule: when the new path exists, ask him for another name; then update every knowledge page, `TODO.md` entry and agent-state record that cites the old path. In both cases rewrite the batch's `disposition.json` atomically with the new path and a `reason` naming the correction, rebuild the index and run lint, regenerate the Page and `update` it, and `answer` on the Page where the document now is.

After every verification passes, atomically record a `filed` disposition with the generated identifiers and relative filed paths. For a mixed batch, its disposition reason also names every deliberately unfiled duplicate range and the matched existing source identifier and relative path. Replace `NEXT_SESSION.md` after a substantial ingest.

Complete only when source files, immutable batch evidence and terminal disposition, confirmed plan, knowledge pages, agent state, index, and lint agree.

After filing, offer the optional OCRia-1 transcript (`transcribe.py <doc-id or path>`, README section *Optional OCRia-1 transcript*) for hard OCR cases: lab or other dense tables, poor scans, faint or shaded print, stamps, box-printed codes; never run it by default (~90 s per page, ~6 GB download).

## 6. Report

Lead with the outcome and the spot-check Page link. List filed or deliberately skipped documents, urgent actions, and unresolved items. Keep the response short and point to paths for detail.
