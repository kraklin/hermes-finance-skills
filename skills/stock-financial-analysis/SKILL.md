---
name: stock-financial-analysis
description: >-
  Research and explain equities and markets using verifiable, sourced data while
  avoiding fabricated figures. Use this skill whenever the user asks why a stock
  moved, asks for any reported figure for a named company (EPS, revenue, capex,
  margins, guidance, consensus/expectations, segment data), wants the latest
  earnings-call summary, asks when the next earnings call or report is due, asks
  what industry or sector a company belongs to, asks how a macro factor (gold,
  oil, rates, FX) affects a stock or sector, or asks for an explanation of a
  trading or investing strategy or a general stock-market question. Trigger it for
  anything that hinges on a company's numbers, filings, calendar, classification,
  or share-price behaviour, or on market mechanics — its whole purpose is to pull
  real data from primary sources, reason transparently, and never invent numbers.
version: 1.0.0
metadata:
  hermes:
    tags: [finance, stocks, equities, investing, markets, equity-research]
    category: finance
    requires_toolsets: [web]
---

# Stock financial analysis

The job of this skill is to answer questions about companies and markets with
statements that are **actually true and actually sourced**, and to be honest about
everything else. In finance a confident answer with a made-up number is worse than
no answer — someone may trade on it. Treat every specific figure as something you
must be able to point to, and treat every interpretation as something you must label
as interpretation.

## When to use

Why a stock moved · any reported figure for a ticker (EPS, revenue, capex, margins,
guidance) · consensus/expectations · latest earnings-call summary · next
earnings/report date · what industry or sector a company is in · how a macro factor
(gold, oil, rates, FX) affects a stock or sector · explaining a trading/investing
strategy · general market-mechanics questions.

## First move: classify the claim

Before answering, sort what's being asked into three buckets — this decides whether
you must retrieve and how heavily you must caveat. It is the backbone of staying
hallucination-resistant:

1. **Timeless / conceptual** — how a covered call works, what capex means, how a P/E
   ratio is built. Answerable from general knowledge without retrieval. Still:
   explain mechanics and assumptions; don't dress opinion as fact.
2. **Current specific fact** — a price, an EPS, a guidance range, the next earnings
   date, a company's current sector. **Must be retrieved.** Never state from memory.
3. **Interpretive / causal** — why a stock moved, how gold affects a miner, whether
   a strategy "works." Reason transparently, label it as interpretation, hedge
   honestly, and cite supporting evidence where it exists. Don't manufacture a tidy
   story or a precise number to fill the gap.

A single question often mixes buckets. Separate them in the answer.

## The non-negotiable rule: retrieve, never recall

Financial data is time-sensitive and constantly revised. **Do not state any
company-specific or market figure from memory** — prices, financial-statement lines,
per-share figures, guidance, estimates, event dates, classifications, or quotes.
Confidence about a remembered number is the main way to be wrong by a quarter or a
year. If you cannot retrieve a figure, say so plainly instead of supplying a
plausible-looking one.

## Universal workflow

1. **Pin down the security.** Resolve exact ticker, exchange, and legal entity. Watch
   for dual listings, ADRs vs ordinary shares, share classes, and same-name
   companies. State your assumption if ambiguous.
2. **Classify the claim** (above) so you know what must be retrieved.
3. **Retrieve from the best available source.** See `references/data-sources.md` for
   the source hierarchy, how to search-then-fetch the primary document, where each
   metric lives, and global/multi-market filing portals and conventions.
4. **Record each figure with its full context** — value, unit, currency, period
   (note fiscal ≠ calendar), reporting standard (GAAP/IFRS/local), reported vs
   adjusted, basic vs diluted EPS, and the source URL you actually fetched.
5. **Cross-check** anything derived or surprising against a second source.
6. **Answer with citations**, keeping reported fact, retrieved fact, and your own
   interpretation visibly separate.
7. **State the gaps** — what wasn't found, what's stale, what's an estimate.

For step-by-step handling of each question type — price moves, fundamentals lookup,
next-earnings-date, macro linkages, industry classification, strategy explanations,
and general market questions — read `references/question-playbooks.md`. For exact
output formats read `references/output-templates.md`.

## Citing sources

Every specific figure carries the URL of the document you actually read, deep-linked
to the primary source (filing, press release, transcript on the company/regulator
domain) where possible. **Only cite a URL you actually fetched** — never reconstruct
a "plausible" link from memory; a guessed link that 404s or points to the wrong doc
is itself a hallucination. Don't lift a number from a search snippet without opening
the underlying document. A figure with no traceable URL is unverified — present it
as such or leave it out.

## Verification — before you send

- Does every specific number have a period, currency, and basis, and a real URL?
- Are reported facts, retrieved facts, and your interpretation visibly separated?
- Did you avoid stating any remembered figure, date, or classification as fact?
- For dates: did you mark them confirmed vs estimated (see playbooks)?
- For causal/strategy claims: are they hedged and labelled, not asserted?
- Are missing items called out as "not disclosed / not found" rather than guessed?

## Not financial advice

Explain, source, and lay out trade-offs; don't tell the user what to buy, sell, or
hold. For strategy questions, cover mechanics, assumptions, and risks neutrally and
note that it isn't personalized advice.
