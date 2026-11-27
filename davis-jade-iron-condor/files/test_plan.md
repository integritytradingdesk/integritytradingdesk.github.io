# Episode 02 test plan (pre-registered)

Written and committed 2026-11-11, **before any Episode 02 backtest ran**. The parameters below are fixed. Results are reported for every run listed, whatever they show. Any later change is a new, separately labelled run, never an edit to this file.

Sources for each rule are in `../sources.md` (keys `gxGBp-USpGs@mm:ss`, `gZqwCv-tS20@mm:ss`).

## Correction to the design doc (found on the video frames)
- His summary slide (gxGBp-USpGs@18:19, frames 001755/001822) teaches two methods:
  - **Method 1, "According to TT Study":** enter at about 45 DTE and close at 21 DTE, with no profit target.
  - **Method 2, "Timing Your Entry":** wait until SPY has retraced or is oversold, then exit at 40-50% profit or 21 DTE.
- The design's "November version" merged the two. We test each method as taught, and add one decomposition run (M2-NOTIME) so the effect of the timing rule can be seen on its own.

## Common to every run (OptionOmega)
- `underlying: SPY`, `startingFunds: 10000`, `rangeStart: 2013-01-02`, `rangeEnd: 2026-11-10` (last completed trading day when written).
- `openingFees: 0.65`, `closingFees: 0.65` (per contract), no slippage (fills at mid).
- `entryTime: 10:00:00`, every weekday allowed, `maxOpenTrades: 1` (one position at a time; a new one opens on the next entry check after the last closes: "rinse and repeat").
- `maxContractsPerTrade: 1`, `allocationPercentage: 100`. One contract is about $500 of risk on a 5-wide put spread, the small-account size he describes (gxGBp-USpGs@15:03).
- Legs (ids are stable across runs):
  - `sp`: Sell Put, `metricType: Delta`, `delta: 20`, `daysToExpiration: 45`
  - `lp`: Buy Put, `metricType: ChildLeg` of `sp`, `childMetricType: ParentOffset`, `parentStrikeOffset: -5`
  - `sc`: Sell Call, `metricType: Delta`, `delta: 35`, `daysToExpiration: 45`
  - `lc`: Buy Call, `metricType: ChildLeg` of `sc`, `parentStrikeOffset: +1`
- One exit group covering all legs, `profitType: Percentage`.

## Runs
| Run | Change from common | Question |
|---|---|---|
| **M1** | `exitAtDte: 21`, no profit target | Method 1 as taught ("TT study"). Is it profitable, and how does it compare with SPY and T-bills? |
| **HOLD** | no profit target, no DTE exit (held to expiration) | Re-test of the tastytrade slide: 21 DTE vs expiration (win ratio 86% vs 81%, ROC 16% vs 19%, largest loss) |
| **M2-RSI** | `maxProfit: 50` or `exitAtDte: 21`; `entryMaxRsi: 30` | Method 2 as taught, "oversold" stand-in = RSI at or below 30 (OptionOmega has no stochastic oscillator) |
| **M2-SMA** | same exits as M2-RSI; instead of RSI, `entrySmaCondition: BelowSma`, `entrySmaLength: 20` | Method 2 with "SPY has retraced" stand-in = SPY below its 20-day average |
| **M2-NOTIME** | `maxProfit: 50` or `exitAtDte: 21`; no entry filter | Method 2's exits without the timing. Isolates whether timing adds anything |
| **JUNE** | `sc` delta 30; `lp` offset −10; `lc` offset +2 (his 520/522 example, gZqwCv-tS20@12:20); held to expiration | The June 2024 version as taught |
| **S-PT40** | M2-NOTIME with `maxProfit: 40` | Sensitivity: his 40-50% range |
| **S-W6** | M1 with `lp` offset −6 | Sensitivity: his 5-6 wide put spread |
| **S-SIZED** | M1 with `capitalPerContract: 2000` (about 25% of the account at risk per trade, compounding) | Sensitivity on size only. **Not his sizing**; labelled as such on screen |

## Measures (computed by `summarize.py` from the saved OptionOmega results and trade logs)
- CAGR, max drawdown and Sharpe as OptionOmega reports them. End value of $10,000.
- Trade win rate = trades with P&L > 0 ÷ all trades. Average win and average loss in dollars.
- Average credit and average buying power: the put-spread width × 100 − credit, which is the max loss below.
- Return on capital at risk per trade = mean(P&L ÷ buying power).
- `credit_below_call_width`: the number of trades whose entry credit is at or below the call-spread width × 100. Those trades carry upside risk, against his rule (gxGBp-USpGs@11:37). They are reported, not dropped.
- Benchmarks on the same dates and the same $10,000: SPY buy-and-hold and T-bills (BIL), from `bench-yf`. Those prices carry the BLOCKER in sources.md.

## Known approximations (to be said on screen)
- Strikes are chosen by exact delta at 10:00 ET. He picks "around" 20/35 delta and says they're "not a hard and fast rule".
- OptionOmega can't make the call width depend on the credit. The call spread stays $1 wide ($2 for JUNE), and trades that break his credit rule are counted instead.
- The "oversold stochastic" and "retraced" rules are replaced by the two stand-ins above.
- One contract at a time on $10,000. Idle cash earns nothing inside OptionOmega, and the T-bill line shows what it could have earned.

## Added after the first results (2026-11-11), labelled post-registration ("P-")
The pre-registered runs never enforced his entry rule that "the total credit … you want it to be more than the width of the call spread" (gxGBp-USpGs@11:37). With the $1-wide call spread, about half of the trades in each run had a credit at or below $100 per contract. These two runs add `minEntryPremium: 1.01` (only enter when the credit is above $1.01 per share). Everything else is unchanged. The pre-registered results stand and are reported alongside these.

| Run | Change |
|---|---|
| **P-M1-CREDIT** | M1 + `minEntryPremium: 1.01` |
| **P-M2-NOTIME-CREDIT** | M2-NOTIME + `minEntryPremium: 1.01` |

## Addendum 2 (2026-11-15), written and committed before any of these runs: his rules exactly, every vague rule as a range
Our rulings: a test of his strategy must follow his rules exactly (no stand-in indicators), and wherever he is vague every reasonable reading is tested, so no single choice of ours decides the result. This supersedes the RSI and 20-day-average stand-ins above. All earlier runs stay in the evidence pack, but runs that break his rules no longer represent his strategy in the video.

**His credit rule is enforced in every run** (gxGBp-USpGs@11:37; gZqwCv-tS20@13:18: credit must be more than the call-spread width): `minEntryPremium` = call width + $0.01 ($1.01 for $1 calls, $2.01 for $2 calls). On a day the credit is too small, no trade is opened and the next eligible day is tried.

**Settings of every run are in `params/<RUN>.json`** (built by `build_runs.py`), sent to OptionOmega unchanged. Common to all: as "Common to every run" above, plus the credit rule. Centre values: put 20 delta, call 35 delta, 45 DTE, puts 5 wide, calls $1 wide.

**Method 2 timing ("Wait till SPY has retraced (or Oversold)", gxGBp-USpGs@17:51, slide 18:19).** Entry days are computed by `signals.py` from SPY daily OHLC (`spy_ohlc_yf.csv`, unadjusted, as a chart shows it). A signal on the close of day d makes day d+1 eligible (no look-ahead). He names the stochastic oscillator but no settings, and gives no number for "retraced", so:
- Stochastic, oversold = %K below the level: lengths 5, 9, 14, 21 × %K smoothing 1 (fast; TradingView default 14/1/3) and 3 (slow; most brokers' 14/3/3), level 20; plus levels 25 and 30 for 14/1 and 14/3. 12 readings.
- Retraced = SPY close at least 2, 3, 5, 7, 10% below its highest close of the last 20 or 60 trading days. 10 readings.
- Retraced = SPY close below its 10, 20 or 50-day average. 3 readings.
- Centre reading for the sensitivity runs: stochastic 14/3/3 below 20.

**Other vague rules, one at a time around the centre:**
| Rule as he says it | Values |
|---|---|
| "anywhere around 45 DTE" (10:39) | 40, 45, 50 |
| put "around 20 Deltas… rough guideline" (10:39) | 15, 20, 25 |
| call "somewhere around say 35 Deltas" (12:06) | 30, 35, 40 |
| put spread "5 to $6 wide" (15:03) | 5, 6 |
| "around 40% - 50% TP" (slide 18:19) | 40, 45 (centre), 50 |
| June: "around 45 days… above 45 rather than below" (01:56, picks 53) | 45, 50, 55 |
| June: put "16 to 20 Deltas" (03:19) | 16, 20, 25 |
| June: call "around say 30 Deltas" (05:14) | 25, 30, 35 |

**Runs (53):**
- Method 1, close at 21 DTE: `M1-C`; `M1-DTE40/50`, `M1-PD15/25`, `M1-CD30/40`, `M1-W6`.
- Method 2 exits without timing (control): `M2-NOTIME-C` (45%), `M2-NOTIME-TP40/50`.
- Method 2 with each timing reading (45% or 21 DTE): `M2-STO-*` (12), `M2-RET-*` (10), `M2-SMA-*` (3).
- Method 2, centre timing, other vague rules: `M2-STO-14-3-20-TP40/50`, `-DTE40/50`, `-PD15/25`, `-CD30/40`, `-W6`.
- `HOLD-C`: method 1 held to expiration (the tastytrade comparison he cites, 4:23).
- June version, held to expiration: `JUNE-C`; `JUNE-DTE50/55`, `JUNE-PD16/25`, `JUNE-CD25/35`.

**Reporting.** Every run is reported in the evidence pack with its settings file, OptionOmega results, trade log and run id. The video shows the range across each family (worst, centre, best), not a chosen point, and the verdict rests on the whole range. Sizing beyond one contract is not his rule and is not shown in the video (S-SIZED stays in the evidence pack only).

## Entry check and OptionOmega fault days (2026-11-17, after the addendum-2 runs)
`check_entries.py` lists every eligible entry day of every run that had no trade open and opened none, and sorts each one by cause. The cause comes from diagnostic OptionOmega runs (`entry_diag/`): the same legs and credit rule on only those days, with no limit on open trades. Margin never stopped an entry: the most any trade needed was 12.6% of the account (`JUNE-DTE50`).

**Fault days.** On 1 to 4 dates per option setup, OptionOmega opens a position that it never logs and books no profit or loss on, but that still fills the one open-trade slot. These dates were found by running every trading day with no credit rule (`entry_diag/probes.json`) and confirmed on 2015-11-12 in four ways (`entry_diag/ghost_2015-11-12.json`). Six runs had a fault day where a real trade should have been. Those six were re-run with all of their setup's fault dates as blackout days, so OptionOmega makes no entry on those dates (`blackoutDays` in their settings files, set by `build_runs.py`):
- `JUNE-DTE50`, `JUNE-DTE55`, `M1-DTE40`, `M1-DTE50`: every result is identical. The fault day itself was the only entry lost, and OptionOmega cannot trade it.
- `M2-STO-5-1-20`, `M2-STO-9-1-20`: the fault trade on 2015-11-12 had blocked valid entries until early January 2016. With the fault date blacked out, two more trades open, on 2015-11-13 and 2015-12-14. End value goes from $13,375.20 to $13,467.80 and from $12,944.80 to $13,018.40.
The earlier run IDs are kept in `entry_diag/fault_rerun_old_ids.json`.

**Result of the check:** every skipped day in all 53 runs has a cause. Either the credit was not more than the call-spread width (17,771 days), or the run's last trade was still open when the test ended (226 days). The fault dates are listed separately as blackout days. A first version of the check had counted 443 untested days near the end of the test as credit failures. A second diagnostic run per setup now tests them (`entry_diag/G??-extra1.json`).

## Exact strike widths (2026-11-18): every run re-run
**What was wrong.** His bought put sits about 5 points below the sold put and his bought call $1 above the sold call (gxGBp-USpGs@15:03, 15:31), and his credit rule is measured against that $1 call spread (11:37). The settings asked OptionOmega for those offsets, but when a strike exactly that far away was not listed, OptionOmega quietly took the nearest one instead. Across the 53 runs, 1,016 trades came out with a different width than their settings: call spreads from $1.50 to $6 wide, put spreads from 0 points (no protective put at all) to 16 points wide. On those trades `minEntryPremium` ($1.01) no longer enforced his rule, because the call spread was wider than $1. In `M1-C`, 36 of 136 trades were affected (26 on the call side). Found by a reviewer of the explainer-visuals design and confirmed against every trade log.

**Fix.** The bought legs now use OptionOmega's `isExactOffset: true` (`build_runs.py`, `base()`): if no strike sits exactly the width away, no trade opens that day and the next eligible day is tried, as for a credit that is too small. All 53 runs were re-run with this setting and nothing else changed. `verify_raw.py` now also fails any trade whose spread widths differ from its settings. The earlier run IDs are in `exact_rerun_old_ids.json`.

**OptionOmega data fault on 2016-09-08.** A second new check in `verify_raw.py` (sold put below SPY, sold call above it) failed on one date only: at 10:00 on 2016-09-08, with SPY at 218.34, OptionOmega's delta-picked "20 delta" put was at 219 to 229, above SPY and above the sold call. Real deltas cannot do that. Nine runs opened a trade that day (`JUNE-C`, `-CD25`, `-CD35`, `-DTE50`, `-DTE55`, `-PD16`, `-PD25`, `M1-CD30`, `M1-PD15`), so it is a blackout day for those nine and they were re-run (`DATA_FAULT_DAYS` in `build_runs.py`). The earlier `M1-PD15` already had this bad trade before today; it had gone unnoticed.

**Entry lists checked.** The 34 runs with signal-day lists were each sent a second time, independently, from their settings files. Trades, end value, CAGR, win rate and drawdown matched every time (`entry_days_resend_check.json`), so the lists were sent exactly.

**Credit-rule comparison.** `NOCREDIT-M1` (method one, exact widths, no credit rule) replaces the old `M1` run as the S12 comparison: 83 of its 163 trades had a credit at or below the $1 width. It is outside every family and not one of the 53.

**What changed in the results.** Method one's centre run ends at $11,282 (was $10,739); method two without timing at $15,446 (was $15,032). One of the 53 now ends below $10,000: `JUNE-C`, $9,880. 36 of 53 end below T-bills (was 27). No run beats holding SPY, timing still never beats the same exits without timing, and method one still never beats T-bills. The script's numbers were updated to match and re-traced by `check_numbers.py`.

**Entry check after the re-run.** With exact widths, a day can now be skipped because no strike sits exactly the width away, which the older diagnostics (run before the fix, when OptionOmega took the nearest strike) cannot show. For each option setup, a new diagnostic with exact widths ran on every skipped day the older ones could no longer explain (`entry_diag/G??-exact1.json`; 7,613 days across the 15 setups). It opened no trade on any of them, apart from three in the last week of the test, which the check already counts as the run's last trade still being open. Because "no trade anywhere" could also mean a broken diagnostic, each setup was also run on 4 days its real run did trade: every one opened all 4 (`entry_diag/exact_controls.json`). Result: every skipped day in all 53 runs has a cause (`entry_check.txt`): his entry rules not met that day, meaning the credit was too small or no exact-width strike was listed (26,870 days); the last trade still open at the end of the test (204); or an OptionOmega unlogged-position fault date (6). Margin never stopped an entry: the most any trade needed was 8.7% of the account (`JUNE-C`).

## Explainer visuals (2026-11-18)
S03, S04, S07 and S12 show animated explainers built by `explainers.py` (called from `make_visuals.py`). Every number on them is read from the trade logs: the main example is the trade `M1-C` and `M2-NOTIME-C` both opened on 2024-03-11 (SPY 509.43, 490/485 puts, 521/522 calls, $1.03 credit; method one closed it 2024-04-05 for +$20.80, method two at its 45% target on 2024-03-21 for +$45.80). The credit-rule failure example is the `NOCREDIT-M1` trade nearest that date with a credit below its call width: 2024-02-26 ($0.94 against a $1 call spread). SPY's price line uses only the underlying prices recorded in our OptionOmega trade logs (42 points from 2023-12-01 to 2024-03-11); no Yahoo data. The stochastic curve in S04 is a labelled illustration with no real prices or dates. Each piece appears when the narration names it, timed from the ElevenLabs word alignment (`audio/S##.json`).

## Explainer beats (2026-11-19)

S03, S04, S07 and S12 were rebuilt as word-timed beats with motion (design:
`docs/superpowers/specs/2026-11-19-ep02-explainer-beats-design.md`). Each beat starts on a named word in
the ElevenLabs alignment (`audio/S##.json`) and adds one thing: a line drawing in, a strike dropping in,
a bar growing, a number counting, or a definition card. Every number is read in code from the same
sources as before: `trades_M1-C.csv` and `trades_M2-NOTIME-C.csv` (the 2024-03-11 trade),
`trades_NOCREDIT-M1.csv` (the 2024-02-26 failing example and the 163-trade credit strip, 83 at or below
the $1 width), and `params/M1-C.json` / `params/M2-NOTIME-C.json` for the S07 settings and method two's
45% target and 21-day exit. The S04 price pullback and stochastic oscillator are a labelled illustration:
a made-up line and the stochastic formula run on that same line, no real prices or dates.

## OptionOmega quote faults (2026-11-19): affected runs re-run
**What was wrong.** Some trades in OptionOmega's logs were opened on option prices that cannot be real: a $1 call spread priced at $1.04 to $2.41 (more than it can ever be worth), a spread priced at zero or below, or several legs carrying the same flat 2.50 price. On those trades the credit, and so the profit, is not one a trader could have had. Found while building the S12 explainer (a -$47 credit in `NOCREDIT-M1`), then checked across every trade log: 75 of the 3,882 trades in the 53 runs, in 27 runs, plus 6 in `NOCREDIT-M1`. In some runs they were a large share of the profit (`M1-PD15`: 9 trades, 52% of its profit; `M1-C`: 3 trades, 20%).

**Fix.** `verify_raw.py` now fails any trade whose put or call spread is not priced above 0 and below its width, or whose closing cost is outside what an iron condor can cost. `verify_raw.py --record-faults` writes each failing entry date, per run, to `quote_fault_days.json`, and `build_runs.py` makes each one a blackout day for that run only, as for the 2016-09-08 fault: no entry that day, and the next eligible day is tried. The 28 affected runs were re-run. Blacking out a day sometimes moved the entry to a neighbouring day with the same bad quotes, so this was repeated until every run passed: three rounds for most, five for `JUNE-CD25` and `NOCREDIT-M1`. 107 run-days are blacked out in all (51 distinct dates). The earlier run IDs are in `quote_fault_rerun_old_ids.json`.

**Copies checked.** Every final raw file was either built by script from the OptionOmega tool output or, where typed, re-fetched from OptionOmega by a separate check and compared value by value (22 runs, 2,117 trade rows, no differences).

**Entry check.** Days that the removed trades used to cover had never been tested by the diagnostics, so each affected option setup got one more exact-width diagnostic on those days (`entry_diag/G??-exact2.json`, 9 setups). None opened a trade. Every skipped day in all 53 runs again has a cause (`entry_check.txt`): entry rules not met (27,022 days), last trade still open at the end (204), or an unlogged-position fault date (6); plus 114 blacked-out fault days.

**What changed in the results.** Method one's centre run ends at $10,798 (was $11,282); method one's range is $10,068 to $11,765. Method two without timing ends at $15,282 (was $15,446), and is now slightly ahead of its 40% and 50% profit-target versions ($15,224 and $15,246). Closing at 21 days and holding to expiration now end almost level ($10,798 against $10,832). `NOCREDIT-M1`: 84 of 163 trades at or below the $1 width (was 83). Unchanged: 52 of 53 end above $10,000, 36 of 53 below T-bills, none beat holding SPY, timing never beats the same exits without timing, method one never beats T-bills. The script was updated and re-traced by `check_numbers.py`.

**Limit.** This check only catches prices that cannot happen. A wrong price that still looks possible (for example HOLD-C's $1.92 credit on a 5-point put spread on 2015-07-24, high but not impossible) cannot be told apart from a real one.

## Addendum 3 (2026-11-20): like-for-like sizing and interest

**T-bill source.** The T-bill benchmark now comes from the US Treasury's daily 13-week bill rate (coupon equivalent, evidence/treasury_13w.csv, sources.md "tbill-ust"), compounded daily at rate/365, instead of Yahoo's BIL. The design named FRED DTB3; FRED timed out from this machine on 2026-11-20 (both its csv and text endpoints), so the Treasury's own series, also public domain, is used. $10,000 in T-bills from 2013-01-02 to 2026-11-10: $12,930.18 (1.87% a year), was $12,583.04 (1.67%) with BIL, which carries a fund fee. With the new line, 39 of the 53 runs end at or below T-bills (was 36).

**A: interest on idle cash (overlay.py, no new runs).** Each run's account is rebuilt day by day from its trade log: idle cash (account minus the open trade's buying power) earns the 13-week rate, profits land on close dates. Check: at a zero rate it reproduces every saved run's OptionOmega ending value to the cent (tests/test_overlay.py). Check: M1-C with every profit set to zero ends at $12,850.53, below T-bills ($12,930.18), as it should with about $389 tied up. Results (results.json `end_value_int`): M1-C $10,798.40 -> $13,876.94; M2-NOTIME-C $15,282.00 -> $19,101.32; M2-STO-14-3-20 $11,603.80 -> $14,847.79; HOLD-C $10,831.60 -> $13,764.50; JUNE-C $9,880.00 -> $12,609.26. Of the 53 runs, 1 ends at or below T-bills with interest (JUNE-C), against 39 without. Range with interest: $12,609.26 to $19,101.32. SPY buy-and-hold: $64,812.81. Approximation: OptionOmega sizes each trade on its own funds, without the interest; for one-contract runs that changes nothing.

**B: sized and compounding runs, written and committed before any of them ran.** He sizes by dollars at risk per trade ($500 for a small account, gxGBp-USpGs 0:31 and 15:03; $1,000 on a $10,000 account, gZqwCv-tS20 11:51) and sets no contract cap. He never says whether the size should grow with the account, so we test it as a range: risk 5%, 10% or 20% of the current account per trade. The levels are our choice; 5% is about his $500 on $10,000 and 10% his $1,000 on $10,000. This is our test of a rule he leaves open, not his rule. OptionOmega cannot size by risk directly; it opens one contract per `capitalPerContract` of current funds, so capitalPerContract = the base run's average risk per contract (results.json `avg_risk`) / level, with no contract cap (`maxContractsPerTrade` 0). Every other setting, blackout days included, is the base run's (build_runs.py `sized`). Bases: M1-C, M2-NOTIME-C, M2-STO-14-3-20 and HOLD-C at all three levels, JUNE-C at 10% and 20% (at 5% its $15,555 per contract is more than the $10,000 account, so it could never trade). 14 runs, capitalPerContract:

- SZ05-HOLD-C 7813
- SZ05-M1-C 7785
- SZ05-M2-NOTIME-C 7754
- SZ05-M2-STO-14-3-20 7807
- SZ10-HOLD-C 3906
- SZ10-JUNE-C 7778
- SZ10-M1-C 3893
- SZ10-M2-NOTIME-C 3877
- SZ10-M2-STO-14-3-20 3904
- SZ20-HOLD-C 1953
- SZ20-JUNE-C 3889
- SZ20-M1-C 1946
- SZ20-M2-NOTIME-C 1939
- SZ20-M2-STO-14-3-20 1952

Each sized run goes through verify_raw and check_entries like every other run, and every one is reported. Interest on idle cash (A) is applied to them too. Approximation: OptionOmega sizes on its own funds, without the interest, so with interest the sized runs would hold slightly more contracts late on; the overlay does not add them. The SPY comparison at the same risk: for each run, a mix of SPY and T-bills, rebalanced at each month end, whose worst drawdown equals the run's OptionOmega max drawdown (overlay.py `matched_mix`). SPY prices are still Yahoo's (BLOCKER in sources.md).

**SPY at the same risk (results.json `spy_mix_*`).** For each run, the share of SPY (rest in T-bills, rebalanced at each month's last trading day) whose worst drawdown equals the run's OptionOmega max drawdown, found to 0.00001 (0.001 of share moves the drawdown about 0.08 points). Centre runs, with interest vs the same-risk mix: M1-C (-5.17%) $13,876.94 vs $16,543.05 (14.2% SPY); M2-NOTIME-C (-3.46%) $19,101.32 vs $15,262.55 (9.5%); M2-STO-14-3-20 (-2.93%) $14,847.79 vs $14,886.51 (8.1%); HOLD-C (-9.19%) $13,764.50 vs $20,004.08 (25.4%); JUNE-C (-17.95%) $12,609.26 vs $30,345.06 (50.7%). Of the 53 runs, 23 end above their same-risk mix with interest: method one 0 of 8, method two without timing 3 of 3, method two timed 17 of 25, June version 0 of 7.

**B results (2026-11-20).** All 14 sized runs pass verify_raw (no quote faults). Each opened and closed on exactly the same days as its base run, with the same profit or loss per contract (only the contract count differs), so the base runs' entry checks (check_entries.py) carry over unchanged. Contract counts round down, so on $10,000 the 10% level opens 2 contracts (about 7.8% at risk) and the 20% level 5 (about 19.5%). Every run, $10,000 start (end; with interest on idle cash; OptionOmega max drawdown; most contracts; SPY share of the same-drawdown mix and its end):

| Run | End | With interest | Max drawdown | Most contracts | Same-risk SPY mix |
|---|---|---|---|---|---|
| SZ05-HOLD-C | $10,831.60 | $13,764.50 | -9.19% | 1 | 25.4% SPY, $20,004.08 |
| SZ05-M1-C | $10,798.40 | $13,876.94 | -5.17% | 1 | 14.2% SPY, $16,543.05 |
| SZ05-M2-NOTIME-C | $15,282.00 | $19,101.32 | -3.46% | 1 | 9.5% SPY, $15,262.55 |
| SZ05-M2-STO-14-3-20 | $11,603.80 | $14,847.79 | -2.93% | 1 | 8.1% SPY, $14,886.51 |
| SZ10-HOLD-C | $11,663.20 | $14,598.82 | -17.54% | 2 | 49.5% SPY, $29,756.51 |
| SZ10-JUNE-C | $9,880.00 | $12,609.26 | -17.95% | 1 | 50.7% SPY, $30,345.06 |
| SZ10-M1-C | $11,282.20 | $14,437.39 | -13.26% | 3 | 37.0% SPY, $24,266.20 |
| SZ10-M2-NOTIME-C | $31,411.80 | $37,075.82 | -12.07% | 8 | 33.6% SPY, $22,931.90 |
| SZ10-M2-STO-14-3-20 | $13,891.80 | $17,512.16 | -7.63% | 3 | 21.0% SPY, $18,580.57 |
| SZ20-HOLD-C | $12,432.60 | $15,010.02 | -39.73% | 6 | 100.0% SPY, $64,812.81 |
| SZ20-JUNE-C | $9,760.00 | $12,288.34 | -33.71% | 2 | 100.0% SPY, $64,789.58 |
| SZ20-M1-C | $13,550.20 | $17,092.79 | -28.4% | 8 | 82.8% SPY, $50,118.36 |
| SZ20-M2-NOTIME-C | $121,455.00 | $134,969.11 | -22.73% | 62 | 65.1% SPY, $38,150.43 |
| SZ20-M2-STO-14-3-20 | $21,059.40 | $25,903.76 | -15.94% | 10 | 44.8% SPY, $27,569.19 |

T-bills $12,930.18; SPY $64,812.81 (max drawdown -33.72%). SZ10-JUNE-C is identical to JUNE-C: its $7,778 per contract never fit twice in the account. Only SZ20-M2-NOTIME-C ends above holding SPY ($121,455.00, max drawdown -22.73%, up to 62 contracts); it sizes the best of the 53 one-contract versions, so it is not a neutral pick. The same level on method one ends at $13,550.20 with a -28.40% drawdown, and on HOLD-C at $12,432.60 with -39.73%.

**Rulings after the final review (2026-11-20).** (1) The 5% level and SZ10-JUNE-C never held more than one contract: the account never reached two times capitalPerContract, so their results equal the one-contract runs. They stay in the record as run, and the video says so (S141, sizing_range.png). Because contracts round down, each level is a ceiling on the share at risk ("up to"). (2) Drawdowns stay OptionOmega's (`max_dd`, marked to market, trades only, no interest); the interest overlay only realises profit on close dates, so its drawdown would understate intra-trade swings. Matching the SPY mix to OptionOmega's deeper drawdown gives each run more SPY, which is the stricter comparison. The video says the whole-account basis applies to end values. (3) A trade still open at the range end has no row in the trade log, so its buying power earns interest in the overlay for its last weeks; at most about $100 on the largest run (SZ20-M2-NOTIME-C), and nothing that changes a count. (4) S13 and S24 say "of the 53" / "at one contract" so they do not contradict the sized result in S141.

**SPY source change (2026-11-20).** SPY buy-and-hold and the same-risk mix now read evidence/spy_tv.csv (TradingView, dividends reinvested) instead of benchmarks_yf.csv (Yahoo). Same 3,486 days and the same total growth; every result moved by under $0.50 and no count changed (sources.md, bench-tv).

**Race chart start point (2026-11-20).** The S10 and S13 race charts rebased each line to its first month-end (2013-01-31), so their end labels left out January 2013 (Hold SPY showed $63,237 against $64,813 in results). make_visuals.equity() now puts the $10,000 start on 2013-01-02 in front of every series; tests/test_visuals.py checks the lines end at the quoted values. The S13 line label is now "Method two" so it fits the frame.

## Addendum 4 (2026-11-21): matched to SPY's worst drop, written before any of these runs

**Why.** Our ruling: the benchmark is SPY bought with all $10,000 on 2013-01-02 and held (dividends reinvested, spy_tv.csv), not the SPY and T-bill mix. Its worst drop, -33.72%, is the target. Each version is sized up until its own worst drop reaches that target, and then its end value is compared with SPY's $64,812.81. The same-risk mix (Addendum 3) leaves the video; it stays in results.json as run. This sizing is our comparison, not his rule, and the video says so.

**Which versions.** All 53 one-contract versions of Addendum 2 (HOLD-C, the 8 M1, the 3 M2-NOTIME, the 25 timed M2, the 9 M2-STO-14-3-20 sensitivities, the 7 JUNE), each with every setting of its one-contract run (params/<RUN>.json, blackout days included) except sizing.

**Sizing.** OptionOmega's own Allocation % (`allocationPercentage`): the share of current funds put into each trade, contracts = what that share's buying power allows, no contract cap (`maxContractsPerTrade` 0), `capitalPerContract` unset. Sizing compounds with the account.

**Minimum allocation (reported for every version).** The largest one-contract buying power (`buyingPowerRequired`) in that version's one-contract trade log, as a share of the starting $10,000: the least that opens one contract on every trade. From the existing logs: $399 (3.99%) for most, $499 (4.99%) for the 6-wide put spread, $390 to $398 for a few timed runs, $796 to $799 (about 8%) for the June version.

**Search.** One OptionOmega optimization per version, sweeping `allocationPercentage` from 4% to 100% in steps of 0.5% (the June version from 8%), from a saved base backtest (named "Ep02 drop-match base - <RUN>", tagged ep02-drop-match; saved with our approval 2026-11-21). A cell counts only if its `numberOfTrades` equals the one-contract run's (no trade skipped). The match is the highest valid allocation whose `maxDrawdownPercentage` is no deeper than -33.72%. If even the lowest valid allocation is deeper than -33.72%, the version is shown at one contract with its own drop, deeper than SPY's. If no cell reaches -33.72% even at 100%, the version is shown at 100% with its own (shallower) drop. If drawdown is not monotonic in allocation, the rule above still decides, and the cells are kept (evidence/drop_match/<RUN>_sweep.json).

**Confirmation.** Each match is re-run as an ordinary backtest (params/DM-<RUN>.json), its trade log saved (raw/, save_run.py), checked with verify_raw, and given interest on idle cash (overlay.py). Its trades must open and close on the same days as the one-contract run. Reported per version: minimum allocation, matched allocation, actual average share of the account in buying power at entry (from the trade log), most contracts held, OptionOmega worst drop, end value with and without interest, and the end value against $64,812.81.

**Known approximations.** Both drawdowns are peak to trough, but SPY's is on daily closes and OptionOmega's marks open trades to market through the day, so at an equal number the trade's is the stricter one. OptionOmega sizes on its own funds, without the interest. The 0.5% grid means the matched drop can sit up to one step short of -33.72%; the actual drop is always shown.

**Addendum 4, revised before the search runs (2026-11-21).** (1) One optimizer sweep took about an hour (the pilot, M2-NOTIME-C, 4% to 100%), so 53 would take days. The search instead starts from an estimate made from each one-contract trade log (drop_match.py: same trades, contracts = floor(funds x allocation / buying power per contract), the trough inside a trade from highestLossPercentage), then OptionOmega backtests decide: run the estimated allocation, then step by 0.5% up (if its drop is no deeper than -33.72%) or down (if deeper) until two neighbouring allocations sit either side of -33.72%. The match is the higher allocation not deeper than -33.72% with no skipped trade, as before. Every backtest in the search is kept (drop_match/<RUN>_search.json). The pilot sweep is kept as a check on the estimate. Only the pilot base is saved to the account; the others are not needed. (2) Minimum allocation is measured on the one-contract funds path, not the starting $10,000: the largest buying power per contract divided by the funds on that trade's entry day, since losses shrink the funds (drop_match.min_alloc). It is 3.89% to 4.06% for method one and two at 5 wide, 4.93% to 4.95% at 6 wide, and 7.64% to 8.69% for the June version (drop_match_sim.json). The grid starts at the minimum rounded up to the next 0.5%.

**Addendum 4 results (2026-11-21).** All 53 matched and confirmed in OptionOmega (runs.json `DM-<RUN>`, raw/, params/, trades_DM-*.csv; per-version search in drop_match/<RUN>_search.json; table in drop_match/summary.json). Independent check (drop_match/check.py): every match has a drop no deeper than -33.72% and its +0.5% neighbour is deeper; params equal the one-contract run's except allocationPercentage; trade count, open and close days equal the one-contract run's; profits chain to endingFunds. verify_raw passes on all 53. results.json entries for the earlier runs and the families are unchanged. The estimate (drop_match.py) reproduced every ending value exactly but its drop was often too deep (it treats each trade's worst moment as one point; OptionOmega marks to market daily), so the agents searched upward from it, sometimes in steps larger than 0.5% before refining; untried allocations below each match are listed in the search files. Drops are not always monotonic in allocation (e.g. HOLD-C: 16.5% -35.23, 17.5% -33.82, 18.0% -37.19); the rule takes the highest allocation whose next step up is deeper. Pilot sweep (M2-NOTIME-C, all 193 cells, drop_match/M2-NOTIME-C_sweep.json) gives the same match, 29.5% at -33.72%.

With interest on idle cash, 22 of the 53 end above holding SPY ($64,812.81): all 3 method-two-without-timing versions and 19 of the 34 timed method-two versions. None of the 8 method one, 7 June or the held-to-expiration version does; at SPY's drop they end between $12,288 and $41,491. M2-RET-10-20 never reaches -33.72% (at 100%: -24.44%). The winners hold up to 104 to 911 SPY iron condors at once; fills at the mid price on that many contracts are a further approximation the video must state.

## Addendum 5 (2026-11-22): three SPY comparisons, each defined

Our ruling: the video shows all three, each labelled with the question it answers. Comparison 2 was computed (2026-11-21) before this was written, so it is labelled post-registration; it needs no new runs.

1. **Same money.** $10,000 in the trade at his sizing (one contract, his stated risk per trade: "$500 per trade", gxGBp-USpGs 0:31 and 15:03; "$1,000" on a "$10,000 account", gZqwCv-tS20 11:22-11:51) against $10,000 all in SPY on 2013-01-02, held (SPY_BH, $64,812.81, worst drop -33.72%).
2. **SPY scaled down to the trade.** His sizing kept. Share w of $10,000 buys SPY on 2013-01-02 and is held; the rest sits in T-bills (13-week rate); never rebalanced. w is the largest (to 0.00001) whose account drawdown, on daily closes, is no deeper than the run's OptionOmega max drawdown (overlay.matched_hold; results.json `spy_down_share`, `spy_down_end`). Replaces the monthly-rebalanced mix in the video (the mix stays in results.json as `spy_mix_*`). Counts: 23 of 53 end above it (method two without timing 3 of 3, timed 17 of 25, centre-stochastic sensitivities 3 of 9; method one, held to expiration and June 0).
3. **The trade scaled up to SPY.** Addendum 4 (results.json `spy_up`): Allocation % raised until the trade's drop is closest to SPY's -33.72% without being deeper. Not his sizing. 22 of 53 end above SPY (3 of 3, 16 of 25, 3 of 9; the others 0). Largest positions 104 to 911 contracts among the winners; fills at the mid price on that many contracts are an approximation the video states.

## Addendum 6 (2026-11-22): his sizing against SPY, then 1x to 5x his risk, written before any of these runs

**Our ruling.** The video's comparison is buy-and-hold SPY ($10,000 on 2013-01-02, held; $64,812.81, maximum drawdown -33.72%) against the trade at his sizing (one contract: "$500 per trade", gxGBp-USpGs 0:31 and 15:03). Comparison 2 (SPY scaled down) and comparison 3 (the trade scaled up to SPY's drawdown) leave the video; both stay in results.json as computed (`spy_down_*`, `spy_up`). The video then says that sizing the trade up can raise the gain and also deepens the drawdown, and shows the gain and maximum drawdown at 1x to 5x his risk.

**Runs (20 new).** For each of the five middle readings (M1-C, HOLD-C, JUNE-C, M2-STO-14-3-20, M2-NOTIME-C) and each N in 2, 3, 4, 5: `RX<N>-<RUN>` = params/<RUN>.json with `maxContractsPerTrade` set to N and nothing else changed (allocationPercentage stays 100, maxOpenTrades 1). He sizes by fixed dollars at risk, so N times his risk is N contracts on every trade, not a share of the account. 1x is the existing one-contract run.

**Valid run.** numberOfTrades equals the one-contract run's count, and every trade has numberOfContracts = N. A run that fails either is reported as failing, not adjusted.

**Measures.** End value with interest on idle cash (summarize.py `end_value_int`, the same rule as every other run) and OptionOmega's maxDrawdownPercentage. Fills stay at the midpoint, as in every run; at 5 contracts that is still a small order.

**Results (2026-11-22).** All 20 runs valid: same trade count as one contract, N contracts on every trade; verify_raw OK on all 20 (results.json `risk_x`, runs `RX<N>-<RUN>`). End value with interest / OptionOmega maximum drawdown, 1x to 5x:
- M1-C: $13,877 / -5.17%, $14,824 / -9.43%, $15,770 / -13.01%, $16,717 / -16.05%, $17,664 / -18.68%
- HOLD-C: $13,764 / -9.19%, $14,599 / -17.54%, $15,433 / -25.17%, $16,267 / -32.17%, $17,102 / -38.60%
- JUNE-C: $12,609 / -17.95%, $12,288 / -33.71%, $11,967 / -47.68%, $11,647 / -60.13%, $11,326 / -71.31% (its trades lose money, so more contracts lose more)
- M2-STO-14-3-20: $14,848 / -2.93%, $16,765 / -5.25%, $18,683 / -7.13%, $20,601 / -8.68%, $22,518 / -9.99%
- M2-NOTIME-C: $19,101 / -3.46%, $25,272 / -5.55%, $31,444 / -6.96%, $37,615 / -7.96%, $43,786 / -8.72%
None reaches SPY's $64,812.81. The drawdown is OptionOmega's, on the trades; the end value includes T-bill interest on idle cash, as everywhere in the video. Each run ends with at most one trade still open, left out of endingFunds by OptionOmega, as in the one-contract runs.
