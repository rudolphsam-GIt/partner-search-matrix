# Partner Search Matrix

A small, dependency-free demo of a tool to help you **find compatible partners for your project** — search, score, and reach out to partner firms across the dimensions that actually decide fit.

![Partner Search Matrix — partner finder with live % match scoring](demo/partner-search-matrix.png)

**▶ Live demo: https://rudolphsam-git.github.io/partner-search-matrix/**

The sample dataset uses **data-analytics firms**, but the tool is domain-agnostic — swap in your own partners and criteria and it works for any kind of partner search.

## What it does

Pick what your project needs across five dimensions, and every firm gets a live **% match**:

- **Skills** (scored 0–5, color heatmap): SQL & Modeling, Python / R, BI & Dashboards, Stats & Experiments, Machine Learning, Data Eng / ETL, Cloud & Warehouse.
- **Industries**: Fintech, SaaS, E-commerce, Healthcare, Retail, Media, Gaming, Logistics, Government.
- **Spoken language**, **working time zone** (Americas / EMEA / APAC overlap), and **company size** (Boutique / Mid-size / Large).

Free-text search and click-to-sort on any column round out the filtering.

## How matching works

Every dimension you select contributes to each firm's score, weighted by importance (skills > industries > language > time zone > size) and renormalized across only the dimensions you actually picked. Rows re-sort by match automatically; select nothing and it ranks by overall skill strength. The live weighting is shown under the filters (e.g. *Skills 50% · Industries 33% · Time zone 17%*).

## One-step contact

Hit **Contact** on any firm to open a request that's *auto-drafted from your selections* — the brief names the skills, industries, and constraints you picked, calls out where that firm is strong, and flags any gaps. Add your email and **Send request** hands off to your mail client via `mailto:` with the subject and body pre-filled, ready to review and send. (Firm addresses are demo `.example` placeholders — swap in real ones in the data.)

## Nice touches

- **Shareable links**: your selections are encoded in the URL, so copying the link shares that exact search.
- **Persistent**: filters and theme are remembered across visits via `localStorage`.
- **Light / dark theme** toggle.
- **Accessible modal**: focus-trapped, Esc / overlay to close, returns focus on close.

## Customizing

Everything is one self-contained HTML file — no build step, no dependencies.

- Edit the `PARTNERS` array at the top of the `<script>` block to load your own partners. Every toggle set, column, and the match logic rebuild from the data automatically.
- Dimension importance lives in the `DIM_WEIGHTS` constant.

## Running locally

Just open the file in any browser:

```bash
open demo/partner-search-matrix.html
```

No server required.

## License

MIT — see [LICENSE](LICENSE).
