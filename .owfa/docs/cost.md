# Cost — what an index saves

> Measured on private courseware, 2026-11-30: reading one lecture deck into context costs 3,418 tokens; answering the same question through an indexed workspace costs 198 — the index line that names the deck (91) plus the one page that answers it (107). The method, the raw numbers, and what the measurement does *not* cover are below.

<!-- docs-lint: snapshot 2026-11-30 -->

## Scope

The case is private courseware from one undergraduate course, installed through a domain package into a workspace running the default personal protocol. The index and its loops belong to that protocol; the mechanism — entry, then page — is not specific to it. One course, three lecture decks, one outline and one textbook; this is a measurement of the mechanism, not a benchmark of the ecosystem.

## The claim

A workspace's first contact with a source is the expensive moment: the agent has to bring the text into its context. Every later question about that source should not pay the price again. The index pays once — one line per asset — and later questions read that line plus the page that answers them.

This is one reason the index exists: it keeps the cost of a *second* question off the cost of the first.

## What is counted

| Symbol | Meaning | What it measures |
|---|---|---|
| P | parse cost — tokens of the whole extracted text | a cold agent answering from the raw file, having ingested all of it |
| R | reuse cost — the index line plus the answering page | an indexed workspace answering the same question, having read only those |
| P/R | the ratio | — |

Both sides count content tokens only. System prompt, tool-call syntax and file I/O are excluded — they are not the subject of this comparison, and the indexed path may spend *more* of them (it reads an index, then a page). The claim is about content: how much of the source has to enter the context. **Localization is also excluded**: the tokens spent finding the page inside the deck (a grep, a listing, a second look) are not in R; see *Limits*.

## Method

1. `pdfinfo` gives the page count.
2. `pdftotext -layout` gives the full text, and the same mode gives each page on its own. **One extraction mode throughout** — the numbers below are not reproducible with the default mode (it drops about 4–9% on these files).
3. Tokens are counted with `tiktoken` (`cl100k_base`), run through `uv run --with tiktoken`. A second tokenizer (`o200k_base`) is used as a cross-check, reported below.
4. The index line is a real line from the generated index of the same courseware: 91 tokens for the entry naming a lecture deck, 100 for another week, 69 for the textbook attachment.
5. The measurement is deterministic — same file, same command, same number. What is *not* deterministic is which page answers a given question, so that choice is stated per row.

## Measurements

| Asset | Pages | P (full text) | Answer page | Page tokens | R (line + page) | P/R |
|---|---|---|---|---|---|---|
| Lecture deck A | 29 | 3,484 | median page | 110 | 91 + 110 = 201 | 17.3× |
| Lecture deck B | 27 | 3,418 | page 6, chosen by hand | 107 | 91 + 107 = 198 | 17.3× |
| Lecture deck C | 24 | 3,856 | median page | 135.5 | 100 + 135.5 = 235.5 | 16.4× |
| Course outline | 9 | 5,442 | — | — | — | — |
| Textbook | 987 | 529,997 | mean page | 537 | 69 + 537 = 606 | ~875× |

"Median page" and "mean page" stand in where the question was not pinned to one page; page 6 of deck B is the one page chosen by hand, and it is named for that reason. A question that needs three pages costs three pages.

Cross-check: the same text under `o200k_base` gives P/R of 19.0×, 19.0×, 18.0× and ~880× for the five rows — about ten percent higher on the decks and under one percent higher on the textbook, because the short index line is the tokenizer-sensitive term (91 → 74 tokens) while a page barely moves. The order of magnitude holds; the exact ratio does not.

## What it means

- **Per question.** Re-reading deck B costs 3,418 tokens; the index path costs 198. Across the three decks the ratio is 17.3×, 17.3× and 16.4× — a spread of about five percent.
- **Per term (scenario, not a measurement).** The same deck asked about 200 times: 200 × 3,418 = 683,600 tokens against 3,418 + 200 × 198 = 43,018 — a factor of 16. The first read is paid once; every repeat is paid at the line plus the page.
- **At textbook scale.** 529,997 tokens is larger than the context windows we run (128k), so the file cannot be ingested in one pass on those models. Here the index is not an optimisation: it is what makes the material reachable, one page at a time.
- **What moves the ratio.** It grows with the size of the source and with how often it is asked about. It is stated in tokens rather than money, so it does not follow a price list — but it does follow the tokenizer, and a different agent may retrieve differently.

## Limits

- **R is a lower bound on the retrieval path.** It counts the line and the page, not the work of locating the page. An agent that lists a directory, greps the deck or opens the wrong page first spends more.
- **P is an upper bound on the cold path.** An agent without an index is not helpless: it can grep the file and read one page, paying closer to R. The ratio compares *whole-file ingestion* with *index plus page* — not a competent agent with an incompetent one.
- **Tokenizer proxy.** Counts are `cl100k_base`. Under `o200k_base` the deck ratios rise by about ten percent (19.0×, 19.0×, 18.0×) because the index line is short and short strings tokenize differently; the textbook ratio moves under one percent. The order of magnitude is stable, the second digit is not.
- **The answering page is named for one deck only.** Elsewhere the median or mean page stands in. A question that needs three pages costs three pages.
- **The index line differs per asset.** Entries are real lines of the generated index, one per asset; a line that names two decks (a week summary) is counted once, at its own length.
- **The entry is assumed usable.** A stale or wrong entry sends the agent back to the full text, and the saving disappears. File-backed entries carry a hash of the source and are rebuilt when it changes; directory-backed entries carry the source path.
- **Text-layer PDFs only.** Figure-only or scanned decks extract little or no text; they need OCR first and are out of scope here.
- **Content tokens, not billed tokens.** Prompt caching, batch discounts and provider pricing are not in this page.
- **One case.** One course, three decks, one outline, one textbook, one tokenizer family.
- **Cheaper is not better.** Nothing here says the answer was right. Cost and correctness are separate measurements; the second one is not in this page.

## Reproduce

```bash
pdfinfo deck.pdf | grep Pages                                   # page count
pdftotext -layout deck.pdf - | wc -c                            # bytes of full text (sanity check)
pdftotext -layout -f 6 -l 6 deck.pdf - | wc -c                  # bytes of one page (sanity check)

# tokens, not bytes — pipe the same extraction into a tokenizer
pdftotext -layout deck.pdf - | uv run --with tiktoken python3 -c "import tiktoken,sys; e=tiktoken.get_encoding('cl100k_base'); print(len(e.encode(sys.stdin.read())))"
pdftotext -layout -f 6 -l 6 deck.pdf - | uv run --with tiktoken python3 -c "import tiktoken,sys; e=tiktoken.get_encoding('cl100k_base'); print(len(e.encode(sys.stdin.read())))"
```

Swap `deck.pdf` for the asset and `-f 6 -l 6` for the page that answers the question. The index line is one line of the asset's entry in a generated index; 91 / 100 / 69 tokens are the measured lengths of the three shapes used here.
