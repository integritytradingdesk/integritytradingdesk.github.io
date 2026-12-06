# Episode 02 test plan: Ravish's 9:45 QQQ 0DTE put

**Pre-registered 2026-11-29**, approved by the host ("Approve, skip pre-2022") **before any Episode 02 backtest ran**. The parameters below are fixed. Every listed run is reported whatever it shows. Any later change is a new, separately labelled run, never an edit to this file.

Source: [This Simple 9:45 AM Options Strategy Wins 73% of Trades](https://youtu.be/7S-mGV4D-fI) (2026-10-24). Transcript: `7S-mGV4D-fI_transcript.txt`. Keys below are `7S-mGV4D-fI@mm:ss`.

## His rules (all stated)
| Rule | His words | Key |
|---|---|---|
| Every morning at 9:45, sell a QQQ put at 30 delta expiring the same day | "every morning at 9:45, I sell a put option on QQQ at 30 delta strike expiring the same day" | @1:41 |
| Take profit at 95%, stop at 200%, one bracket order | "I'm going to set my takerit at 95% and my stop loss at 200%" | @2:18 |
| Close at 3:45 if neither hit | "If neither is hit by [3:45]… close my trade manually in the last 15 minutes" | @2:37, @13:35 |
| About $10,000 buying power per contract | "if you have $10,000 you can trade one contract and with 20,000 two contracts" | @11:32, @12:12 |
| Backtest from May 16, 2022 with $100,000 | | @3:01 |
| His backtest has no fees or slippage | "This back test does not include fees or slippage" | @13:52 |

**Vague rule (tested both ways):** "I would consider skipping the trade on those big event days" like CPI or FOMC (@12:55).

## His claims to check
- $556,000 profit on $100,000 in about 4½ years, 52% a year, maximum drawdown 13% (@3:08)
- 73% win rate, 782 of 1,067 trades (@3:28; captions say "1,67", his description says 1,067)
- Average winner $85, average loser $174 per contract (@3:36)
- By year: 2022 ~40%, 2023 80%, 2024 ~40%, 2025 39%, 2026 so far 31% (@3:45)

## Common to every run (OptionOmega)
- `underlying: QQQ`, `startingFunds: 100000`.
- `entryTime: 09:45:00`, every trading day, `maxOpenTrades: 1`.
- One leg: Sell Put, `metricType: Delta`, `delta: 30`, `daysToExpiration: 0`, `useExactDte: true` (same-day expiry only; no trade on a day without one).
- One exit group: `profitType` and `lossType` Percentage, `maxProfit: 95`, `maxLoss: 200`, `exitAtDte: 0`, `exitTime: 15:45:00`.
- OptionOmega's 200% stop means a loss of twice the credit, the option bought back at 3× the credit. That matches his "$1 credit, stop at $3" (@11:46) and his $0.86 → $2.55 example (@8:16).

## Runs
**His window:** 2022-05-16 to 2026-10-23 (the last trading day before the video).
**To date:** 2022-05-16 to 2026-11-27 (last completed trading day). This adds the November 2026 Nasdaq drop that came after his video.

| Run | Sizing | Event days | Costs | Window | Question |
|---|---|---|---|---|---|
| **H-C** | compounding, `capitalPerContract: 10000` | trade | none | his | Can we reproduce his result as he ran it? |
| **H-C-EV** | as H-C | skip CPI + FOMC | none | his | His "consider skipping" reading |
| **H-1** | 1 contract | trade | none | his | The edge per contract without compounding; checks his $85 / $174 / 73% |
| **H-1-EV** | 1 contract | skip | none | his | |
| **D-C**, **D-C-EV**, **D-1**, **D-1-EV** | as above | as above | none | to date | Same four, through the latest data |
| **D-C-F**, **D-C-EV-F** | compounding | trade / skip | fees $0.65 per contract each way | to date | Not his backtest: what fees alone do |
| **D-C-F-S5**, **D-C-EV-F-S5** | compounding | trade / skip | fees + $0.05 slippage on stop-loss fills | to date | Not his backtest: he says live stops can fill worse (@12:02). The size is our choice, so it is a range: |
| **D-C-F-S10**, **D-C-EV-F-S10** | compounding | trade / skip | fees + $0.10 on stops | to date | |

**Runs: 16.**

## Event days
- CPI: BLS release dates. FOMC: the Fed's statement days. Both from the official published calendars, saved in `event_days.csv` with source URLs and download date. Passed as `blackoutDays`.

## Benchmarks (same dates, same $100,000)
- QQQ buy-and-hold, and T-bills (FRED DTB3, as in episode 1).
- The idle-cash interest overlay and the drawdown-matched QQQ + T-bill mix, as in episode 1's like-for-like design.

## Measures (from the saved results and trade logs)
- End value, CAGR, maximum drawdown, Sharpe as OptionOmega reports them.
- Win rate, average win and average loss per contract, trade count; also by calendar year to set against his yearly figures.
- Worst single day and longest losing streak.

## Known approximations (to be said on screen)
- Strikes by exact delta at 9:45. He picks by delta in his broker (in the demo the platform couldn't show delta, so he went "two to three points" below the price, @6:01).
- OptionOmega fills at the mid price and checks the stop on one-minute quotes. Real stops on fast days can fill worse; the slippage runs show how much that matters.

## Decided at registration
- **No runs before May 2022.** QQQ then only had same-day expiries on Mondays, Wednesdays and Fridays, which isn't his setup. The host: skip.

## Finding after the runs (2026-11-29), not a change to any run
- OptionOmega's `capitalPerContract` sizes without regard to margin. From December 2024, when QQQ's price pushed the broker margin per contract above $10,000 (median $9,222, highest $14,957), the compounding runs often held more margin than the account (387 of 1,068 trades in H-C; counts per run in results.json). A broker would not have allowed that many contracts. The registered runs stand as his stated sizing; this is reported with them.

## Erratum (2026-11-29, before any run)
- The line **Runs: 16** above is a counting error. The table lists 14 runs, and those 14 are the registered set (built by `build_runs.py`). Nothing else changes.


## Addendum 1 (2026-11-29), written before it was computed: his sizing, capped by real margin (labelled "P-")
Our ruling: add a clearly labelled run sized so a broker would allow it. Each day: contracts = floor(account ÷ the larger of $10,000 and that day's broker margin per contract), so his "$10,000 a contract" applies until margin per contract exceeds it.

OptionOmega can't size by "the larger of" two amounts, so these are rebuilt from the registered runs' own trade logs. Every trade's strike, fills and exit don't depend on size, so profit scales with contracts. Profit per contract and margin per contract come from each trade's row (profit ÷ contracts, margin ÷ contracts). **Check first:** the same rebuild with "$10,000 a contract" must reproduce H-C, H-C-EV, D-C and D-C-F-S10's OptionOmega ending values. If it doesn't, these runs are dropped and reported as such.

| Run | Built from | Question |
|---|---|---|
| **P-MARGIN-H** | H-C log | His trade, his window, sized as a broker would allow |
| **P-MARGIN-H-EV** | H-C-EV log | Same, skipping CPI/FOMC days |
| **P-MARGIN-D** | D-C log | To date |
| **P-MARGIN-D-F-S10** | D-C-F-S10 log | To date with fees and stops 10¢ worse |

## Exploration (2026-11-29), post hoc: not a run, not a test result
After the registered and addendum runs, to explain the gap to his $656K: the H-C log rebuilt with other sizings (by fractions of margin, and flat amounts below $10,000), chosen after seeing his figures. Kept separate in `explore_sizing.py` / `explore_sizing.md` / `explore_sizing.json`. It may be described on screen only as our explanation, labelled as such, never as a tested result. It changes nothing above.

## Check (2026-11-29): Option Omega's margin is the standard formula
`margin_check.py` / `margin_check.txt`: on every trade of all 14 registered runs, margin per contract = 100 × max(20% of QQQ − out-of-the-money amount, 10% of strike), to the cent. Addendum 1's cap is therefore the standard margin-account cap. His real account's lower figure (@06:29) means a different margin method, which he does not name. Nothing above changes.

## Erratum (2026-11-29, after the runs): dates in "Finding after the runs"
- Margin per contract first went above $10,000 on 2024-11-07 (8 trades in November 2024). The first trade with margin above the account was 2024-12-03. "From December 2024" in that finding refers to the second date. Counts and figures are unchanged (check: margin_check.py logs).

## Erratum (2026-12-05): T-bill source, and the real-account margin
- "T-bills (FRED DTB3, as in episode 1)" under Benchmarks should read: US Treasury "Daily Treasury Bill Rates", 13-week coupon equivalent (`treasury_13w.csv`, `fetch_rates.py`). Every published number uses the Treasury series. No number changes.
- In "Check (2026-11-29)": "His real account's lower figure (@06:29) means a different margin method, which he does not name" is our inference, not something the video shows. Read it as: he says his real account usually shows slightly under $10,000; the video does not show that account or say which dates or margin type the figure is from. Standard margin per contract was last under $10,000 on 2025-05-23 (trades_D-1.csv). No number changes.
