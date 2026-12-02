# Alternative data for security selection

LLM signals from ASX annual reports: risk wording change and competition rank.

Research proposal prepared for an interview (December 2026). The notebook is a small demo that proves the pipeline end to end on BHP, Fortescue and Rio Tinto annual reports. It is not a backtest.

## Pipeline (Azure Databricks)

| Step | What it does | Output table |
|---|---|---|
| 1 Read PDFs | `ai_parse_document` turns each annual report PDF into text | `parsed_reports` |
| 2 Clean text | One text per report, with ticker, fiscal year and report type | `report_text` |
| 3 LLM selection | Claude Sonnet 5.5 selects the risk section and the competitors named | `llm_extraction` |
| 4 Check | Word count of the risk section and number of competitors found | |
| 5 Change score | 1 − cosine between this year's and last year's risk section (LLM semantic similarity, Qwen3-Embedding-0.6B) | `change_scores` |
| 6 Chart | Change score by company | |

## Demo results

| Company | Reports compared | Change score |
|---|---|---|
| Rio Tinto | FY24 vs FY25 | 0.24 |
| Fortescue | FY25 vs FY26 | 0.18 |
| BHP | FY25 vs FY26 | 0.13 |

Only BHP names competitors in its annual reports (in cost benchmarking footnotes). Fortescue and Rio Tinto name none, so competition rank on the ASX needs other sources such as remuneration peer groups or industry peers.

## References

- Cohen, L., Malloy, C., & Nguyen, Q. (2020). Lazy prices. The Journal of Finance, 75(3), 1371–1415.
- Eisdorfer, A., Froot, K., Ozik, G., & Sadka, R. (2022). Competition links and stock returns. The Review of Financial Studies, 35(9), 4300–4340.

## Author

Alejandro Urriago
