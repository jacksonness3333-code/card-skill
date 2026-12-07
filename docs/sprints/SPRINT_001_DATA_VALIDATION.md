# Sprint 001 — Six-card data validation
Kickoff: Monday, 2026-12-07 (US Eastern). Status: ready for kickoff; implementation not yet started.

## Goal
Prove a repeatable, auditable six-card research pipeline before expanding the universe. Read existing agent audit results first; reconcile approved providers and unresolved blockers. Do not run unreviewed third-party code.

## Scope
| Card | Language | Set | Number |
|---|---|---|---|
| Charizard ex SIR | EN | Scarlet & Violet 151 | 199/165 |
| Pikachu AR | JP | VSTAR Universe | 205/172 |
| Pikachu ex SAR | JP | Super Electric Breaker | 132/106 |
| Charizard ex SAR | JP | Shiny Treasure ex | 349/190 |
| Team Rocket's Mewtwo ex SAR | JP | Glory of Team Rocket | 125/098 |
| Mew ex SAR | JP | Shiny Treasure ex | 347/190 |

## Owners and sequence (proposed morning schedule, Eastern)
- 08:00 kickoff: human shares completed Claude/Gemini audits; approve data providers and scope.
- 08:15 Gemini: independently gather benchmark observations; avoid seeing pipeline results until benchmark frozen.
- 08:15 Claude: implement minimal CLI and provider adapters on a separate implementation branch; use mock fixtures until provider access is approved.
- 10:00 checkpoint: exchange benchmark and pipeline output, record blockers.
- 10:30 Codex/ChatGPT: independent review of code, evidence, formulas and discrepancies; no merge until review.
- 11:30 target review: human decides whether to approve next phase. Times are targets, not promised completion.

## Contracts
One observation per row: card_id, language, set, number, variant, grade (raw/PSA9/PSA10), price_type (sold/ask/index), sold_date (nullable), observed_at, currency, amount, USD amount, FX source/date if applicable, URL, marketplace, transaction ID where available, notes.
Population record: card_id, PSA10 count, total PSA graded count, date, URL. Do not combine grading companies.
Use exact variants, exclude lots and mislabeled grades; deduplicate sales. Seek at least 3 valid completed sales per grade from the preceding 30 days; report actual counts, median, window, and exclusions. If insufficient, mark missing/low confidence; no substitution of asks as sales. PSA9 missing permits raw proxy with explicit flag. Missing raw, PSA10 or measured gem rate blocks Buy. Dates must reflect actual observations, not report date.

## Math
g = PSA10 / total PSA graded; EV = (g * PSA10_price + (1-g)*non10_resale)*0.87; profit = EV - raw - 50; ROI = profit/(raw+50); max_raw = EV/1.20 - 50.
Non10 = PSA9 sold median or raw proxy. Keep measured g separate from condition-adjusted scenario. Stress: PSA10 price -20%, g minus 0.15 (floor zero). No rounding before final display.
Eligibility: raw $50–500, set at least six calendar months old, ROI >=20%; evidence gates override mathematical eligibility. No purchases, sales, paid subscriptions, unsupported scraping, or spreadsheet writeback in this sprint.

## Deliverables
- Gemini benchmark CSV and source notes (private storage if terms or personal details prohibit publication).
- Claude minimal CLI, documented exact invocation, tests, normalized output and run log; deterministic mock run and live run only where permitted.
- Reviewer reconciliation report: raw/9/10 discrepancies >10% relative to benchmark (handle missing/zero explicitly), population differences, pass/fail by card, formula and edge-case tests.
- Report counts as k of n: 6 identities, 18 price slots, 6 population slots, 6 calculations; distinguish raw fallback and missing values, do not count estimates as verified.
- Record actual provider costs, limitations, next action, owner, and status. Exit: 6 identities, correct calculations where evidence permits, no fabricated observations, reproducible run, explicit gaps. If live coverage is insufficient, report partial success and stop expansion.

## Privacy and coordination
Public fork: no credentials, private Sheet URLs, portfolio, budget, personal data or restricted exports in commits. Keep original upstream code intact. Use separate branches, freeze benchmark before comparison, review PRs before merging. Human must launch Claude and Gemini; no assumed cross-agent automation.
