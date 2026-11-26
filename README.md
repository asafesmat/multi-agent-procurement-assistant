# 🛒 Multi-Agent Procurement Assistant (CrewAI)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![CrewAI](https://img.shields.io/badge/CrewAI-multi--agent-orange)
![Runs on](https://img.shields.io/badge/Runs%20on-Google%20Colab-yellow)

A multi-agent AI system that helps a company **search for products, compare prices and specifications from several web sources, and generate a professional procurement report** with a ranked recommendation.

Add a screenshot of the report, then uncomment the next line:
![Report preview](Docs/report_preview_2.png)

---

## 🎯 Use case

**Nile Tech Solutions** (a software company, 60 employees) needs **25 laptops for developers**.

| Requirement | Value |
|---|---|
| Budget | $1,200 per unit, $30,000 total |
| RAM / Storage | ≥ 16 GB / ≥ 512 GB |
| CPU | Intel Core i5 / Ryzen 5 or better |
| Weight | ≤ 2.0 kg |
| Scoring weights | price 40%, specs 35%, value 25% |

All agents share this company context.

---

## 🧠 How it works

```mermaid
flowchart LR
    A[Company context] --> B[Search Agent<br/>Tavily]
    A --> C[Roundup discovery<br/>review sites]
    B --> D[Scraping tool<br/>ScrapeGraph + fallback]
    C --> D
    D --> E[Validation<br/>PASS / FAIL / MISMATCH / UNVERIFIED]
    E --> F[Scoring and ranking<br/>tiers + sensitivity]
    F --> G[Analyst Agent]
    G --> H[Report Writer Agent]
    H --> I[HTML report<br/>+ grounding check]
```

| Stage | What it does | Tools |
|---|---|---|
| **Search Agent** | Finds candidate laptop models that fit the company context | CrewAI, Tavily Search |
| **Roundup discovery** | Extracts models from review-site roundups (PCMag, Tom's Guide, TechRadar, ...) | Tavily, ScrapeGraph |
| **Scraping tool** | Reads price and specs from each product page with a Pydantic schema; falls back to Tavily Extract + Gemini when a page fails | ScrapeGraph, Tavily, Gemini |
| **Validation** | Checks every model against the must-have specs and labels it `PASS`, `FAIL`, `MISMATCH` or `UNVERIFIED` | Plain Python |
| **Scoring and ranking** | Tiers (A, B, C), weighted score, sensitivity analysis under 3 weightings | pandas |
| **Analyst Agent** | Turns the verified ranking into a recommendation | CrewAI, Gemini |
| **Report Writer Agent** | Writes the report text from the analyst output | CrewAI, Gemini |
| **HTML report** | Built in code from verified data, with a grounding check on the text | Python |

The Analyst and the Report Writer run as a **sequential crew**: the second agent receives the first agent's output as context.

---

## 🔑 Design decisions

- **The LLM decides, the code calculates.** Prices, gaps, totals and scores are computed in Python and passed to the agents as ready-made values. The agents are told never to calculate.
- **Grounding check.** Every dollar amount in the generated text must exist in the data, otherwise it is flagged. A second check catches internal field names leaking into the text.
- **Verification before trust.** The scraped page is compared with the model the search stage claimed (model match, specs, price). Models that fail or cannot be verified are never scored as if they were fine.
- **Rule-based exclusions.** Apple Silicon and Snapdragon laptops (the requirement is Intel/AMD), gaming laptops, tablets, and Chromebook/Googlebook devices (not Windows/Linux development machines) are removed.
- **Tiers before scores.** A = meets everything, B = near miss (up to 25% over budget), C = within budget but one value needs confirmation. Tier order overrides the raw score.
- **Honest report.** Limitations are generated from the actual run (for example, which model was penalised for an older CPU, and how many candidates could not be verified).

---

## 📊 Sample result

Report generated on 26 November 2026. The full report is in [`Sample Output/procurement_report.html`](Sample Output/procurement_report.html) (download it and open it in a browser).

| # | Model | Tier | Price | RAM / Storage | Total score |
|---|---|---|---|---|---|
| 1 | Lenovo ThinkPad E14 Gen 5 | A | $892 | 16 GB / 512 GB | 59.8 (older-generation CPU, 15-point penalty applied) |
| 2 | MSI Prestige 16 AI Evo | B | $1,449 | 32 GB / 1 TB | 60.9 |
| 3 | Lenovo ThinkPad T14 Gen 6 | B | $1,431 | 16 GB / 512 GB | 32.8 |
| 4 | ASUS Zenbook 14 OLED | C | $999 | 16 GB / 512 GB | 69.6 (needs confirmation) |

**Recommendation:** Lenovo ThinkPad E14 Gen 5, about **$22,300 for 25 units** (within the $30,000 budget), **subject to price and availability confirmation** because the price comes from a review page, not a live store listing.

20 candidates were examined: 11 had a usable price and specs (4 ranked, 7 excluded), and 9 could not be scored.

---

## ⚠️ Known limitations

- The scraping step is a custom tool called from plain Python. It is **not** a separate agent inside the crew.
- **No cross-retailer price comparison.** Each model's price comes from a single source page.
- Many manufacturer pages (Lenovo, HP) do not show a price in the page text, so most prices come from review pages and are **not live prices**.
- Page extraction is not fully repeatable: the same URL can return different data between runs.
- The CPU check uses the processor tier; older generations (Intel 12th/13th gen, Ryzen 3000-6000) only get a score penalty.
- Scoring weights and thresholds are assumptions that a real company would tune.
- Free-tier quotas apply (for example about 20 Gemini requests per day per model, and limited ScrapeGraph credits).

---

## 🚀 Getting started

The notebook is designed for **Google Colab**.

1. Upload `procurement_assistant.ipynb` to Colab.
2. Add these **Colab secrets** (key icon in the left sidebar) and enable notebook access:
   - `TAVILY_API_KEY`
   - `GEMINI_API_KEY`
   - `SCRAPEGRAPH_API_KEY`
3. Run section 1 (install), restart the session, then run the sections in order.
4. First run: in section 6 set `RUN_SEARCH_AGENT = True` once. It saves `candidates.json`. After that, set it back to `False`.
5. Section 16 has `RUN_REPORT_AGENTS`. Set it to `False` to reuse the saved `analysis.json` and `report_content.json` instead of calling Gemini again.
6. Section 17 writes `procurement_report.html`.

> ⚠️ Sections 9 to 14 call Tavily and ScrapeGraph, and section 16 calls Gemini. A full run consumes API credits and quota.

### Replay the scoring and report from saved data

The [`cache/`](cache/) folder contains the data of the reported run. To rebuild the ranking and the report without scraping again:

1. Copy the files from `cache/` next to the notebook.
2. Run sections 1 to 4, 8, 11 and 12 (definitions only).
3. Run this cell:

   ```python
   import json, pandas as pd
   all_records = json.load(open("scraped_all_raw.json"))
   all_records = [clean_numbers(r) if r.get("ok") else r for r in all_records]
   df_v3 = pd.DataFrame([validate(r) for r in all_records])
   ```

4. Run sections 15, 16 and 17.

---

## 📁 Repository structure

```
.
├── procurement_assistant.ipynb      # the full pipeline (with saved outputs)
├── Sample Output/
│   └── procurement_report.html      # the generated report
├── Docs/                            # screenshots
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🛠️ Tech stack

CrewAI · Tavily Search / Extract · ScrapeGraphAI · Google Gemini (`gemini-3-flash-preview`, `gemini-3.1-flash-lite`) · pandas · Pydantic · Python

---

## 🔮 Roadmap

- [ ] One sequential crew with a dedicated Scraping Agent (search, collect, scrape, analyse, report)
- [ ] Multi-retailer price comparison for the top candidates
- [ ] Operating system and dev-environment check as a schema field instead of keyword rules
- [ ] A cache mode so the whole notebook can run without spending credits
- [ ] Support other product categories through a configurable company context

---

## 👤 Author

**[Asaf Esmat]** · [LinkedIn](https://www.linkedin.com/in/asaf-esmat-557004357)

## 📄 License

MIT. See [LICENSE](LICENSE).
