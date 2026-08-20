# FinanceFlow Capital — SMB Loan Default Risk, Discovery to Live Decisioning

**An FDE-style engagement, end to end:** audit a lender's raw loan export,
encode their underwriting rules as an enforceable data contract, train and
explain a default-risk classifier, generate plain-English underwriter
briefs with Claude, automate the daily decisioning workflow in n8n, and
brief the Head of Credit Risk on what it means for their business.

## The brief

FinanceFlow Capital handed over a 400-row export of recent SMB loan
applications and asked for an AI system that flags high-risk loans before
they're funded. The raw file had real problems — missing scores, missing
outcomes, revenue figures that couldn't be true as written — so before any
model could be trusted, the data itself needed to be audited, contracted,
and cleaned. That's the shape of the engagement below: **discover → gate →
model → explain → automate → communicate.**

![FinanceFlow Capital daily automation architecture](docs/architecture_diagram.svg)

## What's in here

| Stage | Deliverable | What it does |
|---|---|---|
| Discover | `notebooks/financeflow_profiling.ipynb` | Automated data audit (ydata-profiling) + 5 written findings a credit analyst would actually ask about |
| Gate | `notebooks/financeflow_gx.ipynb` | 6 Great Expectations rules encoding FinanceFlow's underwriting data contract, with a pass/fail Data Docs report |
| Model | `notebooks/financeflow_model.ipynb` | Class-weighted Random Forest classifier + feature importances, explained in analyst terms, not just metrics |
| Explain | same notebook, Part D | LangChain + Claude generates a 3-part underwriter brief for every Decline/Review loan |
| Automate | `workflows/financeflow_n8n_day1_data_pipeline.json`, `workflows/financeflow_n8n_day2_automation.json` | Two production-shaped n8n workflows: a daily data-quality gate, and a decision-routing pipeline that emails, Slacks, and logs outcomes |
| Communicate | `docs/financeflow_briefing.docx` | A 5-paragraph briefing for a non-technical exec, written to the constraints an exec briefing actually has (no jargon, no more than 4 sentences, one specific ask) |

## Engineering decisions worth calling out

A few choices in here are the actual point of the exercise — the parts
that separate "a model that scores loans" from a system a lender could run
in production:

- **Class-weighted training, not just accuracy.** Only ~28% of the clean
  batch defaulted. A classifier optimizing for raw accuracy could hit 85%+
  by mostly predicting "no default" — useless for triage, since catching
  defaults is the entire point. `class_weight='balanced'` forces the model
  to actually learn the minority class instead of taking the shortcut.
- **The model never makes the final call.** Every Decline/Review loan gets
  a Claude-written brief and a human sign-off step (an internal analyst
  email) before anything customer-facing happens. Nothing in this pipeline
  auto-contacts a loan applicant.
- **Two single-responsibility n8n workflows, not one mega-workflow.** Day 1
  (data quality) and Day 2 (decisioning) are separate, independently
  schedulable workflows connected only through a shared Google Sheet — so a
  bad data day blocks scoring without ever touching the automation layer,
  and either half can be debugged, re-run, or swapped out on its own.
- **Update-by-key, not append, for the daily write-back.** Day 2 marks
  each actioned loan by matching on `loan_id` and updating its row, rather
  than appending a new one. It's a small choice, but it's the difference
  between a sheet that stays accurate and one that silently duplicates
  every row it touches on every run.
- **Credentials live in n8n's credential store, not in a node parameter.**
  Every external call (Sheets, Slack, Gmail, Anthropic) is wired through
  n8n's built-in credential system rather than a hardcoded token, so
  rotating a key is a config change, not a workflow edit.
- **The default-rate discrepancy is explained, not hidden.** The clean
  batch's 28.5% default rate is ~3x the industry benchmark and double
  FinanceFlow's own reported rate. Rather than quietly using it, the audit
  findings and the exec briefing both call this out directly: it's a
  one-time discovery export, not the live book, and the daily Google Sheet
  feed is what lets the model recalibrate toward FinanceFlow's real numbers
  over time.

## Project layout

```
financeflow_capital/
├── data/
│   ├── financeflow_raw.csv          # 400 rows, as exported, quality issues intact
│   └── financeflow_clean.csv        # 330 rows, quality issues removed
├── notebooks/
│   ├── financeflow_profiling.ipynb  # Part A — ydata-profiling audit
│   ├── financeflow_gx.ipynb         # Part B — Great Expectations data contract
│   └── financeflow_model.ipynb      # Part C+D — classifier + LangChain briefs
├── outputs/
│   ├── financeflow_profile.html            # ydata-profiling report
│   ├── financeflow_gx_report.html          # GX validation results (flat copy)
│   ├── gx_data_docs/                       # full GX Data Docs site (browse index.html)
│   ├── financeflow_feature_importance.png  # top-10 feature importance chart
│   └── financeflow_decisions_today.csv     # Decline/Review loans + underwriter briefs
├── workflows/
│   ├── financeflow_n8n_day1_data_pipeline.json  # Part E, Day 1 — data quality gate
│   └── financeflow_n8n_day2_automation.json     # Part E, Day 2 — decision routing
├── docs/
│   ├── financeflow_briefing.docx      # Part F — 5-paragraph Head of Credit Risk briefing
│   └── architecture_diagram.svg       # Day 1 + Day 2 n8n architecture, referenced above
├── requirements.txt
└── README.md
```

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace notebooks/financeflow_profiling.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/financeflow_gx.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/financeflow_model.ipynb
```

Notebooks are self-contained and use relative paths (`../data`, `../outputs`),
so run them from inside `notebooks/`, in the order above — Part C+D reads
`financeflow_clean.csv` directly and doesn't depend on the other two. All
three were re-executed from a clean state (outputs wiped, kernel restarted)
as part of this build, with zero errors and byte-identical results across
runs — `random_state=42` makes the classifier fully reproducible.

## Part D — live Claude API

`financeflow_model.ipynb` builds a real LangChain `PromptTemplate` +
`ChatAnthropic` chain for the underwriter briefs. If `ANTHROPIC_API_KEY` is
set in the environment, it calls Claude live; otherwise it falls back to a
deterministic local generator built from the same fields, so the notebook
and the `financeflow_decisions_today.csv` deliverable still run end-to-end
without a key. To generate live briefs:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
jupyter nbconvert --to notebook --execute --inplace notebooks/financeflow_model.ipynb
```

## Part E — n8n workflows (Day 1 + Day 2)

Two single-responsibility workflows, chained through the credit team's
Google Sheets, both importable directly into n8n (Workflows → Import from
File). Each expects credentials for Google Sheets, Slack, Gmail, and/or
Anthropic to be configured in your n8n instance; swap the placeholder
`documentId` values for your real sheet IDs.

**`financeflow_n8n_day1_data_pipeline.json`** runs at 08:00. It reads
today's raw applications from the `Daily Import` sheet, gates them on the
Part B underwriting data contract, and posts either an all-clear or a
Claude-drafted plain-English alert to Slack. Its only job is to answer
"is today's file clean enough to score" — it doesn't touch decisions.

**`financeflow_n8n_day2_automation.json`** runs at 08:30, once the
`financeflow_model` pipeline has scored the clean batch into the
`Decisions` sheet. It filters to today's rows, posts a decision digest to
`#credit-team`, emails each Decline's underwriter brief to the internal
analyst inbox (never the applicant), and marks each flagged row as
actioned with an **update-by-`loan_id`** rather than an append — so
re-running the workflow can never duplicate a row in the sheet.

That `Daily Import` sheet is the same growing source the model retrains
against, so the mix of applications — and the resulting default rate —
evolves daily rather than staying fixed at whatever the initial seed
batch happened to contain.

## Key audit findings (see Part A/B notebooks for full detail)

- 30 applications are missing `credit_score`, 25 are missing `default_flag`,
  and 15 have a negative `annual_revenue_usd` — 70 of 400 rows (17.5%) fail
  the data contract and cannot be scored until corrected.
- The default rate in the usable rows is ~28.5%, well above both
  FinanceFlow's reported 14.2% book-wide rate and the 9.8% industry
  benchmark. This is expected, not a red flag: the 400-row file is a
  one-time **Day-1 discovery export**, not the live book. In production,
  new applications land in the `Daily Import` Google Sheet continuously,
  the model retrains against that growing history on a schedule, and the
  default rate is expected to drift toward the 9.8–14.2% range as real
  outcomes accumulate — worth tracking after each retrain, but not a
  reason to distrust today's pipeline.
