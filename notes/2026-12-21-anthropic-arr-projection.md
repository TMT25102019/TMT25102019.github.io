# Anthropic: year-end ARR projection

Published: 21 December 2026. Research cut-off: 21 December 2026.

Working projection. Figures marked "estimate" are third-party or our own calculations, not company disclosures.

> **We expect Anthropic's reported ARR to exceed $92bn at end-December. That headline understates momentum: the S-1 run-rate definition makes the Dec 31 print the most holiday-depressed of the year. On a holiday-adjusted basis, underlying ARR is closer to $100bn, and we expect a strong January as the distortion unwinds.**

## Executive summary

1. **Trajectory:** end-October ARR was $81bn. November grew about 10% month-on-month, implying about $89bn at end-November.
2. **Our view:** reported ARR above $92bn by end-December, despite concerns over competition from OpenAI's GPT-6.3.
3. **Expert view is higher:** an expert call targets $100–110bn, citing year-end cloud-credit expiry.
4. **The definition explains the gap:** the last 28 days of usage set the usage component. Six of Q4's eight holidays fall in that window, a usage-ARR headwind of about 14%.
5. **January should be strong:** the Jan 31 window contains one holiday. The mechanical rebound outweighs the pull-forward of demand from January into December.
6. **Key risks:** the token price war, a spend plateau among corporate buyers, and a compute ceiling below 1 GW for inference.

## 1. Data points

| Date | ARR | Month-on-month | Status |
|---|---:|---:|---|
| End-October | $81bn | n/a | Last disclosed |
| End-November | ~$89bn | ~+10% | Estimate (81 × 1.10 = 89.1); expert reference range $89–91bn |
| End-December, our view | >$92bn | >~+3.4% | Floor, not a point estimate |
| End-December, expert target | $100–110bn | +12% to +24% | Expert call; cited as both a range and a single $110bn |

Drivers cited on the expert call:
- Summer projects moving from pilot to production, with token usage multiplying at large pharma and financial-services customers.
- Hyperscalers (AWS, GCP) account for 48% of revenue.
- Hyperscalers have told enterprises that unused cloud credits expire at year-end and cannot roll over, pulling spend into Q4.
- Management has flagged that ARR could flatten or dip in Christmas week as institutions close their books.

## 2. The run-rate definition

Anthropic's S-1 defines run-rate revenue as:

- **Usage:** fees from the last 28 days × 13 (28 × 13 = 364 days, a straight annualisation of four weeks).
- **Subscriptions:** monthly subscriptions × 12.

The final 28 days alone set the usage component, so any holiday in that window feeds directly into reported ARR. Subscriptions are unaffected.

## 3. The holiday distortion

| Quarter-end | Holidays in quarter | Holidays in final 28 days | Usage revenue headwind | Usage ARR headwind |
|---|---:|---:|---:|---:|
| Q1 | 3 | 0 | ~2% | 0% |
| Q2 | 2 | 1 (Juneteenth) | ~1% | ~2% |
| Q3 | 2 | 1 (Labor Day) | ~1% | ~2% |
| Q4 | 8 | 6 (Christmas Eve to Dec 31) | ~5% | ~14% |

Source: SemiAnalysis (2026). Method: a holiday or weekend day carries half the usage revenue of a normal workday.

Q4 usage ARR: (20 workdays + 8 weekend days × ½) ÷ (14 workdays + 14 days off × ½) = 24 ÷ 21 = **1.14**.

Holidays squeezed into the final 28 days cost nearly three times as much in ARR terms as in revenue terms.

## 4. Holiday-adjusted December ARR

The adjustment applies only to usage. Sensitivity to the usage share of a $92bn reported figure:

| Usage share of ARR | Adjustment factor | Holiday-adjusted ARR |
|---:|---:|---:|
| 60% | 1.084 | ~$100bn |
| 75% | 1.105 | ~$102bn |
| 90% | 1.126 | ~$104bn |

Calculation: adjusted ARR = $92bn × (usage share × 1.14 + subscription share × 1.00).

Interpretation: our >$92bn reported floor and the expert's $100bn low end are broadly consistent once the holiday effect is stripped out. Reaching the expert's $110bn on a reported basis would need underlying growth to overcome a ~14% usage headwind in the seasonally weakest weeks, which we see as an upside case only.

## 5. January: why we expect a strong print

- **Mechanical rebound:** the Jan 31 window (4–31 January 2027) contains one holiday (Martin Luther King Day, 18 January). On the same method: (19 workdays + 9 days off × ½) ÷ 21 = 23.5 ÷ 21, about **+12%** on the usage leg with flat underlying demand.
- **Pull-forward offset:** the expert call argues that credit expiry pulls demand from January into December. That is use-it-or-lose-it spend and may not recur.
- **Net view:** the mechanical rebound should outweigh the pull-forward. January is the cleaner read of underlying momentum.

## 6. Scenarios: end-December reported ARR

| Scenario | Reported ARR | Assumption |
|---|---:|---|
| Downside | ~$92bn | Holiday flattening dominates; OpenAI 6.3 takes share |
| Base | $92–95bn | Our view; underlying ~$100bn on a holiday-adjusted basis |
| Upside | $100–110bn | Expert view; credit-expiry pull-forward offsets holidays |

## 7. Risks and constraints

**Pricing and spend**
- Ramp and OpenRouter data point to a Q4 price war that halves blended token prices.
- Total corporate AI spend has largely plateaued since July, although weekly token usage is still growing.
- The Jevons multiplier is just over 1x: a 10% price cut yields slightly more than 10% usage growth and single-digit revenue growth.
- Anthropic's ~10% November growth against a flat market implies share gain, or concentration in heavy users.

**Concentration**
- November AI spend per user per month averaged $10,100 for the top 1%, $790 for the top 10% and $16 at the median. ARR is exposed to a small number of accounts.
- 48% of revenue via hyperscalers raises a gross-versus-net question, and a dependence on enterprise credit commitments that reset in January.

**Compute**
- All of Anthropic's global inference reportedly runs on less than 1 GW.
- Separately, Anthropic and OpenAI are each estimated at 1.8m B300-equivalents. These two figures need reconciling (training versus inference, installed versus contracted) before either is relied on.

**Competition**
- OpenAI's GPT-6.3 is a stated risk to the December outcome rather than a base-case driver.

## 8. Read-across from OpenAI's financing (FT, 20 December)

- Lenders are tightening chip-backed terms for OpenAI (3-year tenors versus 5) and its $20bn equity round is downsized. Anthropic listed last month.
- A private capital executive describes a divergence: Anthropic "is growing, their outlook is good and they still need financing", while credit for OpenAI is getting harder.
- If OpenAI chases a revenue inflection through pricing, that reinforces the price-war risk to usage ARR. If it sells compute capacity, that could ease Anthropic's constraint.

See also: [OpenAI: from a run-rate pause to a monetisation problem](2026-12-06-tmt-note-a-weekend-of-ai-confidence-shocks.md).

## 9. Points to challenge

- The $89–91bn end-November figure is an estimate; Anthropic has never published a November figure.
- Pharma and financial-services token growth is cited on the expert call without figures.
- The ~14% headwind rests on SemiAnalysis's half-a-workday assumption.
- The usage versus subscription split is not yet confirmed, so section 4 is a sensitivity, not a forecast.
- The S-1 definition is as recorded in our notes and still to be checked against the filed text.

## 10. What to watch

1. Reported Dec 31 ARR against the >$92bn floor.
2. Late-December daily usage, the best leading indicator given the 28-day window.
3. Jan 31 ARR after credits reset: the clean test of underlying momentum.
4. Disclosure of the usage and subscription mix, and gross versus net treatment of hyperscaler revenue.
5. OpenRouter share data after GPT-6.3.

## Sources

1. Expert call Q&A on Anthropic ARR drivers and year-end target (notes, December 2026).
2. Internal view, 30 November, and the Cybersecurity report, 7 December 2026. Yahoo Finance link cited in the original note was truncated.
3. SemiAnalysis (2026), holiday headwind analysis of usage-based ARR.
4. Anthropic S-1, run-rate revenue definition.
5. Ramp and OpenRouter data on token prices, AI spend and user concentration (as summarised in research notes, December 2026).
6. Financial Times, 20 December 2026, on OpenAI's financing terms. URL not recorded.
