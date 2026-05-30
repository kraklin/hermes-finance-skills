# Data sources and retrieval

How to find real figures and which source to trust. Read this whenever you need to
retrieve a company or market figure.

## Source hierarchy (prefer the top)

1. **Primary company disclosures** — 10-K, 10-Q, 8-K, earnings press releases,
   official investor presentations, and earnings-call transcripts on the company's
   IR site. Ground truth for reported figures.
2. **Regulatory / exchange filings** — the original document on the relevant
   national portal: SEC EDGAR (US), EDINET / TDnet (Japan), HKEXnews (Hong Kong),
   BSE / NSE announcements (India), SGX (Singapore), DART (Korea), and the
   exchange/regulator filing page wherever the company is primarily listed.
3. **Reputable financial press and data providers** — Reuters, Bloomberg, FT, WSJ,
   and established market-data services. Good for context, consensus, and the
   reported narrative around a price move.
4. **Aggregators** — fine for a quick lookup, but verify any figure that matters
   against a higher tier before relying on it.

Avoid forums, anonymous blogs, promotional "stock pick" sites, and social media as
sources of fact. Use them only as evidence of *sentiment*, and label them as such.

## How to retrieve with web search + fetch

You have web search and web fetch — no structured market-data feed — so figures come
from documents you locate and open.

- **Search to find the document, then fetch the document to read the figure.**
  Snippets are summaries and are often imprecise or stale; do not lift a number from
  a snippet if it matters. Open the filing, release, or transcript and read it in
  context.
- **Go to the source's own domain** — find the company's IR page or the filing
  portal and fetch from there, rather than trusting a third-party restatement.
- **For prices and "today" data, search with the current date** and treat any price
  as point-in-time: state the as-of timestamp, because a fetched price is a snapshot,
  not a live quote.
- **Use multiple searches for multi-part questions** — one per metric or event — and
  reconcile what you find.
- **Only cite a URL you actually fetched.** Record it the moment you read a figure
  from it. A guessed or reconstructed URL that 404s or points to the wrong document
  is itself a hallucination.

## Where common items live

- **EPS** — earnings press release and income statement (10-Q/10-K). Report GAAP and
  adjusted separately if both are given; default to diluted and say so.
- **Revenue / margins** — income statement; segment revenue is in the segment note.
- **Capex** — cash-flow statement, *investing* section ("purchases of PP&E"). It is
  not on the income statement.
- **Guidance** — earnings release and the call (prepared remarks or an outlook
  slide). Always tie guidance to the period it covers.
- **Consensus / "expectations"** — analyst consensus estimates. Source them
  explicitly, label them as estimates (not actuals), and give the date and, where
  available, the number of analysts and the range. A lone consensus point without
  context is fragile.
- **Earnings-call content** — the transcript and prepared-remarks deck.
- **Next earnings/report date** — the company's IR "events" page is authoritative
  when it has announced a date; exchange calendars and data providers otherwise.
  Distinguish a **confirmed/announced** date from an **estimated/expected** one (many
  sites project from historical timing). See the playbook for how to label this.
- **Industry / sector classification** — the company's own business description in
  its latest filing for what it actually does, plus a standard taxonomy (e.g. GICS
  sector → industry group → industry) for the label. Cite both.

## Global and multi-market conventions

Coverage spans US, Europe, and Asia, where conventions differ enough to cause real
errors if assumed away:

- **Reporting frequency.** Much of Europe and Asia reports half-yearly, not
  quarterly, sometimes with lighter interim disclosure. "Latest results" may be a
  half-year — verify which.
- **Fiscal years vary.** Japanese and Indian companies commonly use a March
  year-end; others differ. Don't assume December. State the fiscal period and note
  divergence from the calendar.
- **Currency.** Report each figure in its native currency and label it. Convert only
  when asked, and state the FX rate and its date. Never silently mix currencies.
- **Accounting standard.** IFRS dominates outside the US; local standards exist too.
  Flag the standard when comparing companies across regions; don't compare a US-GAAP
  figure against an IFRS one without saying so.
- **Number formats.** Indian filings often use lakh/crore (1 crore = 10 million).
  Normalize carefully and show the conversion.
- **Listing form.** A company may trade as a local ordinary share and as an ADR/GDR
  with a different ticker, currency, and share ratio. Be explicit about which line
  you're quoting.
- **Language.** Prefer the company's official English filing where one exists; note
  if you're relying on a translation.
