# hermes-finance-skills

A [Hermes Agent](https://hermes-agent.nousresearch.com) skill tap for financial and
stock-market research. Skills here are built to pull real data from primary sources,
reason transparently, and avoid fabricated figures.

## Skills

| Skill | What it does |
| --- | --- |
| `stock-financial-analysis` | Research and explain equities and markets with sourced, verifiable data — why a stock moved, fundamentals (EPS, revenue, capex, guidance, consensus), latest earnings-call summaries, next earnings dates, industry/sector classification, macro linkages (gold/oil/rates/FX), strategy explanations, and general market questions. Web search + fetch retrieval; global coverage incl. US, Europe, and Asia. |

## Install

Add this repo as a tap, then install the skill:

```bash
hermes skills tap add <your-org>/hermes-finance-skills
hermes skills search stock
hermes skills install <your-org>/hermes-finance-skills/stock-financial-analysis
```

Or install the single skill directly without subscribing to the whole tap:

```bash
hermes skills install <your-org>/hermes-finance-skills/skills/stock-financial-analysis
```

Once installed it is available as a slash command, e.g.:

```text
/stock-financial-analysis why did NVDA drop after earnings?
/stock-financial-analysis latest call summary and capex for 7203.T
/stock-financial-analysis when is the next earnings call for ASML?
```

## Requirements

The skill declares `requires_toolsets: [web]`, so it surfaces only when a web
toolset (search + fetch) is available — it relies on retrieval and shouldn't run
blind. If you want it visible regardless, remove that line from the skill's
frontmatter.

## Repo layout

```
hermes-finance-skills/
└── skills/                                  # default tap path
    └── stock-financial-analysis/
        ├── SKILL.md                         # lean core, always loaded when triggered
        └── references/                      # loaded on demand via skill_view(name, path)
            ├── data-sources.md              # source hierarchy, retrieval, global conventions
            ├── question-playbooks.md        # per-question-type playbooks + hallucination traps
            └── output-templates.md          # exact answer formats
```

If your skills don't live under `skills/`, set a custom path in
`~/.hermes/.hub/taps.json`.

## Note on writability

External/tap skill directories are not a write-protection boundary. If the Hermes
process can write to the installed copy, the agent's own `skill_manage` actions can
modify these files. Use filesystem permissions if you need them kept read-only.

## Disclaimer

These skills produce research and explanations, not financial advice. Figures should
always be verified against the cited primary sources before any decision.

---

MIT License.
