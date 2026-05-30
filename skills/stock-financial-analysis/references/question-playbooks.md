# Question playbooks

Step-by-step handling for each kind of question, with the specific hallucination
traps to avoid. Match the user's question to a section. Always apply the universal
workflow and citation rules from SKILL.md on top of these.

## 1. Why did the stock move?

Price moves are noisy and over-explained; a single clean cause is usually a
simplification. Keep facts and interpretation separate:

1. **What happened** — direction, magnitude (%), and the date/window. Get the actual
   number; don't say "plunged" for a 2% dip.
2. **Reported catalysts** — events sources attribute the move to (earnings beat/miss
   vs consensus, guidance change, an 8-K event, sector or macro news, a rating
   change). Cite each with the source's date.
3. **Interpretation** — labelled as such and hedged: "reporting attributes the drop
   mainly to weak guidance," not "the stock fell because of weak guidance." If
   there's no clear catalyst, say so — "no single catalyst; it tracked a broad
   sector selloff" is often the correct answer.

**Traps:** inventing a reason to satisfy the question; asserting one cause; quoting a
move size from memory instead of checking.

## 2. Fundamentals / data lookup for a ticker

The user wants specific reported numbers (EPS, revenue, capex, margins, guidance,
consensus). Retrieve each from the highest-tier source (see `data-sources.md`),
record value + currency + period + standard + reported/adjusted + URL, cross-check
anything surprising, and present with the data-sheet template. List anything not
disclosed explicitly rather than estimating it.

**Traps:** missing period/currency/basis; mixing GAAP and non-GAAP; treating
consensus as actual; pulling capex from the wrong statement.

## 3. When is the next earnings call / report?

This is a forward-looking date and a prime spot for confident-but-wrong answers.

1. Check the company's IR events page first; then exchange calendars / data
   providers.
2. **Distinguish confirmed from estimated.** If the company has formally announced a
   date, say "confirmed for [date], per [IR page]." If you only have a projection
   from historical timing, say "estimated around [window]; not yet confirmed," and
   name the source's basis.
3. Give the as-of date — schedules change, and a once-true date goes stale.
4. If you can't find a credible date, say so; do not extrapolate one silently.

**Traps:** stating an estimated date as if confirmed; giving a date from memory;
omitting the as-of date.

## 4. How does a macro factor (gold, oil, rates, FX) affect a stock or sector?

Mostly an *interpretive* question. The goal is a transparent transmission mechanism,
not a fabricated number.

1. **Explain the mechanism** in plain terms — e.g. a higher gold price lifts a gold
   miner's realized selling price and margins, with leverage amplifying the effect on
   earnings; a stronger dollar can pressure an exporter's competitiveness.
2. **Distinguish the typical/historical relationship from a prediction.** Say "tends
   to," "historically correlated," not "will." Relationships are regime-dependent and
   can break.
3. **Don't fabricate precision.** Never invent a beta, correlation coefficient, or
   sensitivity ("every $100 in gold adds $X to EPS") unless the company itself
   discloses that sensitivity — then cite it.
4. **Cite where you can** — a company's own disclosed commodity/FX sensitivities,
   reputable analysis — and label the rest as reasoning.
5. Note confounders: the named factor is rarely the only driver.

**Traps:** asserting a deterministic causal link; making up a sensitivity figure;
ignoring that correlations shift over time.

## 5. What industry / sector is a company in? What does it do?

Largely factual but still retrieve and cite.

1. Read the company's own business description in its latest filing for what it
   actually does (and its main segments).
2. Give the standard classification — e.g. GICS sector → industry group → industry —
   and name the taxonomy.
3. Note when a company spans several areas, or when its classification and its
   day-to-day business diverge (a "tech" label on a company that is mostly something
   else). Cite both the filing and the classification source.

**Traps:** classifying from memory; forcing a single label on a diversified firm.

## 6. Explaining a trading or investing strategy

Educational/conceptual — usually answerable without retrieval, but with discipline.

1. **Mechanics** — what the strategy is and how it's executed (e.g. covered call:
   hold the underlying, sell a call against it for premium).
2. **Assumptions and when it's used** — the market view or goal it suits.
3. **Risks and trade-offs** — capped upside, path dependence, costs, tail risk. Be
   balanced; don't sell it.
4. **Empirical claims need a source.** "Strategy X has historically returned Y" is a
   factual claim — retrieve and cite it, or present it as a general belief rather than
   a fact, with the caveat that past performance doesn't predict future results.
5. **Not personalized advice** — say so.

**Traps:** presenting a strategy as a recommendation; stating performance numbers as
fact without a source; downplaying risk.

## 7. General market / mechanics questions

For "how does X work" market questions (short selling, circuit breakers, index
construction, what a yield curve is): answer conceptually and accurately. If the
question turns on a *current* value (today's level, a current rule's threshold,
who runs an exchange now), retrieve that part and cite it. Separate the timeless
mechanics from any current figure.

**Traps:** answering a current-value question from stale memory; blending evergreen
mechanics with an unverified current number.
