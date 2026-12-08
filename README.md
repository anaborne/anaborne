# Immanuel Anaborne

I find where a product or a process breaks for the people using it, and I measure it before anyone builds a fix. At Wharton that was doctoral students hand-matching 60,000+ corporate filings, and the pipeline I built cut the manual work 50%. On my own time I study prediction markets with public data; every study below lost to the market or came back null.

Education: University of Pennsylvania, B.A. Computer Science and English (Creative Writing), August 2022 to December 2026. Available now.

Location: New York, NY

Languages: Python, TypeScript, SQL

Contact: immanuel.anaborne@gmail.com | [anaborne.github.io](https://anaborne.github.io) | [Resume (PDF)](https://anaborne.github.io/resume.pdf)

## Trading infrastructure

- Prediction Market Infra: [github.com/anaborne/prediction-market-infra](https://github.com/anaborne/prediction-market-infra), a two-process Kalshi and Polymarket trading system where a poller decides what to trade and a pre-warmed executor submits it over a Unix domain socket; 395 offline tests.
- Settlement Reconciliation: [github.com/anaborne/settlement-reconciliation](https://github.com/anaborne/settlement-reconciliation), dbt models reconciling a 281-decision trade ledger against a 263-row Kalshi settlement feed at a 93.59% match rate; 82 data tests, and 15 of 15 controls proven to fail when their fault is injected.

## Market studies

- Kalshi Prop Calibration: [github.com/anaborne/kalshi-prop-calibration](https://github.com/anaborne/kalshi-prop-calibration), NFL and NBA player props against free public data. The headline is a null; the finding is that the midpoint convention stops being a probability when one side of the book is absent, which happens on 16.0% of 102,860 scored observations.
- NFL Pricing Model: [github.com/anaborne/nfl-pricing-model](https://github.com/anaborne/nfl-pricing-model), a walk-forward Elo over 272 games graded against the de-vigged market moneyline; Brier 0.224 against the market's 0.212.
- Cross-Venue: [github.com/anaborne/cross-venue](https://github.com/anaborne/cross-venue), whether Kalshi and Polymarket US game moneylines are the same contract; 0 of 74 matched pairs were settlement-identical, and the study stopped at its first gate.

## Tools

- MCP servers: [gdrive-write-mcp](https://github.com/anaborne/gdrive-write-mcp) (in-place Google Drive writes guarded by revision tokens) and [gmail-multi-mcp](https://github.com/anaborne/gmail-multi-mcp) (several Gmail accounts open at once, sending off by default); MIT, CI on Node 18, 20 and 22.
- Freshli: [github.com/anaborne/freshli](https://github.com/anaborne/freshli), a Next.js 15 food-inventory app whose refactor into tested pure functions turned up five live defects; 40 tests run across four timezones.

## Experience

- Mercor and Surge AI, Independent Contractor, AI Model Evaluation, June 2026 to present: designed and ran adversarial evaluation suites testing how frontier LLMs use external APIs, structured data schemas and multi-step developer workflows, and audited AI-written code reviews claim by claim against diffs, test logs and sandbox runs.
- Wharton Accounting Department, Data Engineering Research Assistant, June 2025 to June 2026: integrated more than 60,000 corporate filings through automated ingestion with Pydantic schema validation, deployed a RAG classification pipeline over the OpenAI API that cut manual content mapping by 50 percent, and built entity resolution across more than 500 organizations.
- GoodRun, Product & Software Engineering Intern, May 2024 to August 2024: evaluated third-party feedback vendors, built an in-house React replacement that ended the license fee, and cut production deployment failures 15 percent.

## Leadership

- Korean Student Association, University of Pennsylvania, Executive Board, Corporate Sponsorships, January 2023 to May 2026: ran the sponsor pipeline from first outreach through negotiation and close, and ran 20+ events a year on a $5,000 operating budget, most of it offset by national-brand sponsorships.
- Korean Undergraduate Business Society (Wharton), Senior Consultant, April 2023 to May 2025: built unit-economics and operating-cost models for 5 consumer and retail clients on a 6-person team.
