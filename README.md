# pl-bess-revenue-stack

![tests](https://github.com/kwwaleszczynski-del/pl-bess-revenue-stack/actions/workflows/ci.yml/badge.svg)

**Dashboard: https://kwwaleszczynski-del.github.io/pl-bess-revenue-stack/**

How much can a battery earn in Poland by combining day-ahead arbitrage with balancing services, and how many
megawatts of batteries can the Polish reserve markets absorb before those earnings disappear? This project
backtests a 1 MW battery that sells energy arbitrage and balancing capacity (FCR, aFRR, mFRRd, RR) in the same
hours, on public data of the transmission system operator PSE since the balancing market reform of 14 June 2024,
and then floods the published offer stacks with batteries to see how fast reserve prices fall.

## Key results

1 MW battery, PLN per MW of power per year, last 12 months (23 October 2025 to 22 October 2026). Perfect foresight
unless stated; "chosen a day ahead" offers the previous day's allocation, without knowing the capacity prices:

| Duration | Arbitrage only | Reserves only | **Stacking** | Stacking, reserves chosen a day ahead | Stacking, full year 2025 | Capacity market, 2030 auction terms |
|---|---:|---:|---:|---:|---:|---:|
| 1 h | 207k | 2,202k | **2,528k** | 2,196k | 2,046k | + 62k |
| 2 h | 379k | 3,172k | **3,299k** | 2,985k | 2,710k | + 62k |
| 4 h | 630k | 3,415k | **3,504k** | 3,091k | 2,866k | + 62k |

- **A lone battery earns almost everything from balancing capacity.** For 2 h, stacking was worth 3.30 M PLN/MW in
  the last 12 months, almost nine times arbitrage alone; 99% came from capacity payments: aFRR 60%, mFRRd 25%, FCR 9%,
  RR 5%. A 1 h battery leans on FCR (37%), which needs only 15 minutes of energy.
- **Perfect foresight is worth about a tenth of it.** Without knowing the capacity prices in advance (offering the
  previous day's allocation), reserves only earn 7-8% less and stacking 9-13% less: 2.99 M instead of 3.30 M for 2 h.
- **Which year you get matters as much.** Synthetic years built from the 28 observed months put the 2 h stacking
  result at 2.84-3.41 M (5th-95th percentile, median 3.12 M); the last 12 months sit in the upper half, 2025 below
  the 5th percentile.
- **But the reserve markets are a few hundred megawatts each.** On average PSE bought 192 MW of FCR per
  direction, 452 / 411 MW of aFRR up / down, 465 / 120 MW of mFRRd and 607 MW of RR per hour (hours with demand,
  last 12 months). In every product a block of 75-425 MW of batteries halves the mean clearing price; at 200 MW
  FCR is worth nothing, by construction, as 200 MW bidding zero is more than the 171-197 MW PSE buys.
- **They fill up quickly.** In a fleet of identical 2 h batteries that all stack, revenue per MW falls from 3.30 M
  to 1.80 M with 250 MW, 0.91 M with 1 GW and 0.49 M with 4 GW, where reserves bring only 0.15 M and arbitrage is
  the main income again (arbitrage alone: 0.38 M; arbitrage prices are kept as observed). If all batteries chased
  the same best response at once, revenue would fall below arbitrage alone from 1 GW on.
- **The capacity market adds little for new batteries:** 62k PLN/MW/year under the 2030 auction (465.02 PLN/kW/year
  x KWD 13.39%), against 162k under the 2029 auction (KWD 61.30%).
- **aFRR activation energy** priced ex post with pro-rata activation adds about 254k PLN/MW/year (+8%) for 2 h, but
  30% of that comes from 0.1% of the quarter-hours; with the activation prices winsorised it is 153k (+5%).
- **These are upper bounds** (perfect foresight or a naive forecast that is always accepted, a price-taker until
  the saturation model, rules simplified). They describe what the market paid, not what a project will earn. Not
  investment advice.

![revenue by strategy and duration](docs/img/revenue_stack.png)


## The problem

Battery storage is arriving in Poland at scale: PSE's CEO expected up to about 1 GW of batteries to start
operating in 2026, and the 200 MW / 800 MWh unit in Nowa Wieś Ełcka was energised on 16 June 2026
([Gramwzielone, 19 June 2026](https://www.gramwzielone.pl/magazynowanie-energii/20363672/polska-ma-najwiekszy-magazyn-energii-w-europie-bess-elk-podlaczony-do-sieci)).
A battery has three revenue layers: energy arbitrage, balancing services and, for some, a capacity market
contract. Balancing capacity has been by far the richest layer, but the markets are small: PSE buys a couple of
hundred MW of FCR and a few hundred MW of aFRR per direction. The investment question is how much stacking is
worth today and what is left when gigawatts of batteries compete for a few hundred megawatts of reserves.

## Data

All inputs are public reports of the Polish transmission system operator PSE, read from the reports API
`https://api.raporty.pse.pl/api` without a key. Field meanings and units were checked against the PSE report pages
(raporty.pse.pl) and the API field map ([EndpointsMap.pdf](https://api.raporty.pse.pl/EndpointsMap.pdf)):

| Report | Fields used | Meaning | Resolution |
|---|---|---|---|
| `rce-pln` | `rce_pln` | RCE, day-ahead market price, PLN/MWh | 15 min (hourly values until 30 Sep 2025) |
| `csdac-pln` | `csdac_pln` | SDAC price for the Polish zone, PLN/MWh (downloaded, not used in the results) | 15 min |
| `cmbp-tp` | `fcr_g`, `fcr_d`, `afrr_g`, `afrr_d`, `mfrrd_g`, `mfrrd_d`, `rr_g` | CMBP, price of balancing capacity bought in the basic (day-ahead) procurement, PLN per MW per hour (`zł/MW-h`) | hourly |
| `mbp-tp` | same | balancing capacity bought in the basic procurement, MW | hourly |
| `cmbu-tu` / `mbu-tu` | same without RR | price and MW of balancing capacity bought in the **supplementary** procurement (capacity, not activations); the MW are used for market depth and the aFRR activation ratio | 15 min |
| `popmb-rmb` | `reserve_type`, `pom`, `com` | portfolio offers for balancing capacity in the basic procurement ("Oferty portfolio na moce bilansujące"), published after PSE's final verification: every verified offer, not only the winning ones, anonymous; MW and offer price | hourly, ~6,000 rows per day |
| `eb-rozl` | `eb_afrrg`, `eb_afrrd` | balancing energy from aFRR activated on the European aFRR platform, MWh per 15 min | 15 min, published from 11 July 2025 |
| `crb-rozl` | `ceb_sr_afrrg_cost`, `ceb_sr_afrrd_cost` | average balancing energy price of aFRR activations up / down, PLN/MWh | 15 min, settlement data published with a delay |

Suffix `_g` (góra) is upward, `_d` (dół) downward. RR is only bought upwards. The data are read with
[pse-opendata](https://pypi.org/project/pse-opendata/), which converts `dtime_utc` (the **end** of each interval) to
the interval start and caches monthly Parquet files in `data/` (not part of the repository). Offers are requested
one business day at a time in a single page: the keyset paging of the API skips repeated offers at page
boundaries, so the monthly paged download used before lost 39 of 5,263,971 hourly offers (0.0007 %, 469 MW
offered in total, in 21 of 29 months); the results below include them.

## Rules for batteries in the Polish reserve markets

The balancing rules are the PSE *Warunki Dotyczące Bilansowania* (WDB, terms and conditions related to balancing
under EU Regulation 2017/2195), approved by the energy regulator URE and amended several times a year. In short,
the model holds one hour of full power per MW of aFRR, mFRRd and RR (the WDB states no duration, so this is an
assumption, with 15 minutes as a sensitivity) and 15 minutes for FCR (EU System Operation Guideline, 30 minutes as
a sensitivity); batteries qualify separately per direction; offer price caps apply from 31 July 2026 and a
competition test from 1 December 2026. Details and sources, as read on 22 October 2026 (**they change often; check
the current text before reuse**):

<details>
<summary>WDB rules and EU requirements used by the model</summary>

- **Activation times.** WDB Annex 2 (qualification of balancing service providers, in force since 14 June 2024),
  point 4(7.2): FCR is activated automatically from local frequency measurement with full activation time (FAT)
  up to 30 s; aFRR automatically through PSE's LFC system, FAT up to 5 min; mFRRd manually by PSE, directly, FAT up to
  12.5 min; RR through a change of the base point, FAT up to 30 min.
- **Batteries qualify per direction.** For storage scheduling units (JGM), qualification is carried out separately
  for the generation and the consumption direction (Annex 2, 4(8)), and the unit must be able to activate each
  reserve continuously over its whole qualified range (4(14)).
- **No explicit energy duration for aFRR, mFRRd and RR.** The WDB text does not state how many hours of full power
  a limited-energy unit must hold for these products. Capacity is bought per one-hour procurement period, so the
  model assumes **one hour of full contracted power** per MW of aFRR, mFRRd or RR, and tests 15 minutes as a
  sensitivity.
- **FCR from limited energy reservoirs: 15 minutes.** Article 156(9) of the EU System Operation Guideline
  (Regulation 2017/1485) requires FCR providers with limited energy reservoirs to be able to fully activate FCR
  from the alert state for at least 15 minutes (or a period set by the TSO between 15 and 30 minutes) as long as
  no minimum activation period has been set for the synchronous area. For Continental Europe that proposal is still
  open: [ACER Decision 01/2026](https://www.acer.europa.eu/sites/default/files/documents/Individual%20Decisions/ACER-Decision-01-2026-CESA-NRA-extension-minimum-activation-period-FCRs.pdf)
  of 30 January 2026 extended the regulators' deadline to 17 June 2026, noting that batteries also lose energy in
  normal-state deviations before the alert state, so their reservoir has to be larger than the minimum period
  alone (whether a value has been adopted since was not checked). The model uses 15 minutes and tests 30 minutes.
- **Price caps and a competition test from 2026.** WDB amendment 5/2026 (approved; explanatory note of 14 July 2026)
  introduces from 31 July 2026 an upper limit of balancing capacity offers, until 31 December 2027 at
  5,000 PLN/MW-h upwards and 2,500 PLN/MW-h downwards, and from 1 December 2026 a competition criterion: when
  demand cannot be covered without any single provider, demand in the basic procurement is reduced and offer
  prices are capped at the higher of the clearing price, a reference price and the SDAC price.
- **Planned from 1 December 2026** (amendment 6/2026, sent to URE): connection to the European mFRR platform and
  daily (DLOM) and hourly (GLOM) limits in capacity offers, which let energy-limited providers express their
  daily energy budget directly.

</details>

## Method

**Battery.** 1 MW, durations 1, 2 and 4 h, round-trip efficiency 87% split evenly between charging and
discharging ($`\eta = \sqrt{0.87}`$), usable state of charge 5-95%, at most 1.5 full cycles per day, degradation cost
30 PLN per MWh discharged, state of charge 50% at the start and the end of every day. These are the parameters of
[bess-arbitrage-pl](https://github.com/kwwaleszczynski-del/bess-arbitrage-pl), so the arbitrage-only results can
be compared one to one.

**Daily optimisation.** Every delivery day is a mixed-integer linear program (HiGHS through SciPy). The battery
chooses charging $`c_t`$ and discharging $`d_t`$ (MW) in each quarter-hour $`t`$ ($`\Delta t`$ = 0.25 h) and the
capacity $`r_{h,k}`$ (MW) sold in each product $`k`$ in each hour $`h`$:

```math
\max \; \sum_t p_t \, \Delta t \, (d_t - c_t) \;-\; \kappa \sum_t \Delta t \, d_t \;+\; \sum_h \sum_k \pi_{h,k} \, r_{h,k}
```

where $`p_t`$ is the RCE price (PLN/MWh), $`\kappa`$ the degradation cost and $`\pi_{h,k}`$ the clearing price of the
basic capacity procurement (PLN per MW per hour). Constraints, with $`h(t)`$ the hour of quarter-hour $`t`$ and
$`\uparrow`$, $`\downarrow`$ the upward and downward products:

```math
\begin{aligned}
& s_t = s_{t-1} + \eta \, \Delta t \, c_t - \Delta t \, d_t / \eta , \qquad s_{\min} \le s_t \le s_{\max} , \qquad s_T = s_0 \\
& 0 \le c_t \le P \, u_t , \qquad 0 \le d_t \le P \, (1 - u_t) , \qquad u_t \in \{0, 1\} \\
& d_t - c_t + \sum_{k \in \uparrow} r_{h(t),k} \le P , \qquad c_t - d_t + \sum_{k \in \downarrow} r_{h(t),k} \le P \\
& s - \sum_{k \in \uparrow} T_k \, r_{h(t),k} / \eta \ \ge\ s_{\min} , \qquad s + \sum_{k \in \downarrow} T_k \, r_{h(t),k} \, \eta \ \le\ s_{\max} \qquad \text{for } s \in \{s_{t-1}, s_t\} \\
& \sum_t \Delta t \, d_t \le N \, (s_{\max} - s_{\min})
\end{aligned}
```

The third line is the power headroom: power sold as reserve cannot also be used for arbitrage. The fourth line is
the **SoC reserve**: at the start and the end of every quarter-hour the battery holds enough energy (and enough
empty space) to deliver every contracted MW at full power for $`T_k`$ hours on top of its arbitrage schedule, with
$`T_k`$ = 0.25 h for FCR and 1 h for aFRR, mFRRd and RR (see the rules above). The binary $`u_t`$ forbids
simultaneous charging and discharging; the last line caps throughput at $`N`$ = 1.5 full cycles a day. Products not
bought in an hour cannot be sold.

**Strategies.** *Arbitrage only* ($`r = 0`$), *reserves only* ($`c = d = 0`$, the state of charge stays at 50%)
and *stacking* (everything at once). Stacking contains both other strategies as special cases, so it can never earn
less on any day; the tests check this.

**Perfect foresight.** Each day is solved knowing all prices of that day: the energy prices and also the capacity
clearing prices, so the optimiser picks, hour by hour, the product that pays most. In reality the basic capacity
procurement is settled on the morning before delivery (results published at about 9:00-10:00 on D-1), before the
day-ahead auction, so a battery must decide its reserve offers without knowing any of these prices, and the offers
themselves set prices. The results are therefore **upper bounds** for a small price-taking battery with these
prices and rules.

**Baseline without foresight of the capacity prices.** The battery offers, in every product and hour, the MW of its
perfect-foresight allocation of the previous day at the same local hour (a persistence forecast of all prices). An
offer is paid the day's clearing price; an offer in a product that PSE does not buy in that hour earns nothing. The
arbitrage schedule is then optimised around the fixed reserves on the day's energy prices (they are known after the
day-ahead auction, which closes after the capacity procurement; as in the arbitrage-only case this is still
foresight of the auction result). The previous day's allocation is feasible with the previous day's schedule, so
the baseline can never beat perfect foresight; on the days after a daylight-saving change, where the local hours do
not match, the offered MW are scaled down if no schedule would exist otherwise. The baseline assumes every offer is
accepted, which holds for a small battery bidding zero in a pay-as-cleared market; a battery bidding its
opportunity cost would be rejected in some hours, and from 1 December 2026 the competition criterion of the WDB can
cut the demand in the basic procurement.

**Variant: aFRR activation energy.** Capacity payments are only part of aFRR income: activated energy is paid
too. Since the connection of Poland to the European aFRR platform, PSE publishes the activated aFRR energy and its
average price up and down per quarter-hour. The variant assumes activation pro rata to the battery's share of the
aFRR capacity bought, $`\alpha_t = E^{\mathrm{act}}_t / (\Delta t \, R^{\mathrm{bought}}_t)`$, and energy replaced at
the day-ahead price with losses:

```math
m^{\uparrow}_t = \alpha^{\uparrow}_t r^{\uparrow} \Delta t \left( p^{\uparrow}_t - \frac{p_t}{\mathrm{RTE}} - \kappa \right) ,
\qquad
m^{\downarrow}_t = \alpha^{\downarrow}_t r^{\downarrow} \Delta t \left( p_t \, \mathrm{RTE} - p^{\downarrow}_t - \kappa \, \mathrm{RTE} \right)
```

The schedule from the optimiser is not changed (the state of charge effect is assumed to be rebalanced).

**Saturation.** PSE publishes the anonymous offer stack of every hour of the basic capacity procurement
(`popmb-rmb`). Sorting the offers by price and cutting at the MW bought reproduces the published clearing price
(the market is pay-as-cleared). A block of $`V`$ MW of batteries bidding 0 enters at the bottom of the stack and
pushes the rest up: with demand $`D_{h,k}`$, offers $`i`$ with price $`c_i`$ and cumulative volume $`Q_i`$,

```math
\pi_{h,k}(V) =
\begin{cases}
0 & V \ge D_{h,k} \\
\min \{ c_i : Q_i \ge D_{h,k} - V \} & \text{otherwise}
\end{cases}
```

and when $`V > D_{h,k}`$ every battery is accepted pro rata. Two views use this:

1. *One product at a time:* the mean price over the last 12 months as a function of $`V`$, which shows the MW at
   which each market is full.
2. *A fleet of stacking batteries:* $`F`$ MW of identical 2 h batteries. The fleet offers $`F`$ times $`\bar r`$,
   the running average of the batteries' best responses so far (fictitious play; the first best response replaces
   the lone battery's schedule). Every iteration (1) clears these offers against the offer stacks and **settles the
   averaged schedule at the prices its own offers set**, with pro-rata acceptance when the fleet offers more than
   PSE buys; (2) re-optimises one battery at those prices, with at most $`D_{h,k} / F`$ MW accepted per product and
   hour: the gain over (1) is the **regret**, what a single battery could still earn by deviating, zero in an
   equilibrium; (3) settles, as a lower bound, the case in which every battery switches to that best response at
   once ($`F`$ times the new schedule, cleared ex post): identical price-takers then flood the same products; (4)
   moves $`\bar r`$ to the average of all best responses (weight $`1/n`$ in iteration $`n`$). Twelve iterations; the
   table reports the mean of the last four and their range.

Assumptions of the saturation model: demand stays as bought in the last 12 months; the existing offers do not
change (nobody leaves or reprices); products clear one by one (PSE clears them jointly, with substitution between
aFRR and mFRRd inside the FRR demand); energy prices are not affected (arbitrage saturation is a separate question).

**Capacity market layer.** A capacity contract pays the auction clearing price for the de-rated capacity:

```math
R^{\mathrm{CM}} = p^{\mathrm{close}} \times 1000 \times \mathrm{KWD}
```

in PLN per MW of battery power per year, with $`p^{\mathrm{close}}`$ in PLN/kW/year and KWD the de-rating factor
(korekcyjny współczynnik dyspozycyjności) of batteries in that auction. The layer is reported next to the
backtest, not added inside the optimisation: a capacity obligation also requires delivering power during system
stress events, which the dispatch does not model.


## Results

Snapshot of 22 October 2026: PSE data from 14 June 2024 to 22 October 2026 (861 delivery days; downloaded again on
3 December 2026, when PSE had revised 94 quarter-hour values of the September and October 2026 aFRR settlement data, which
only the activation variant uses), all tables in [`results/`](results/). Revenues are PLN per MW of battery power per
year; "last 12 months" is 23 October 2025 to 22 October 2026.

### 1. The reserve market

| Mean clearing price, PLN/MW/h | FCR up | FCR down | aFRR up | aFRR down | mFRRd up | mFRRd down | RR up |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2024 (from 14 Jun) | 125 | 79 | 217 | 163 | 152 | 150 | 126 |
| 2025 | 88 | 74 | 162 | 121 | 151 | 95 | 91 |
| 2026 (to 22 Oct) | 105 | 97 | 205 | 173 | 184 | 78 | 91 |
| **Mean MW bought, 2025** | 171 | 171 | 461 | 423 | 461 | 150 | 512 |

Balancing capacity is expensive in Poland. An aFRR up megawatt cost 162 PLN per hour on average in 2025, about
37% of the average day-ahead price of a megawatt-hour, and PSE spent **2.6 billion PLN** on the basic capacity
procurement in 2025 (sum of price x MW over all products and hours; the supplementary procurement comes on top).
Prices did **not** fall over the 27 complete months (July 2024 to September 2026; the half June 2024 and the running
October 2026 are left out): the log-linear trends of the monthly means run from -23% a year (mFRRd down) to +15%
(mFRRd up), and none of the seven 95% intervals excludes zero (mFRRd down -23% [-41%, +2%]; monthly prices are
autocorrelated, so the intervals are if anything too narrow). aFRR up had its highest monthly means since June 2024
in September and October 2026 (294 and 299 PLN/MW/h).

![capacity prices](docs/img/reserve_prices.png)

**Prices follow the day-ahead market, with opposite signs.** Hourly prices of upward reserves correlate positively
with the hourly day-ahead price (Pearson 0.43-0.82 by product and year), downward reserves negatively (-0.43 to
-0.73): holding capacity upwards competes with selling energy in expensive hours, holding it downwards is scarce
when prices are low and thermal units are off. Over the last 12 months upward prices peaked at 19:00 (aFRR up 407,
mFRRd up 436 PLN/MW/h on average) and downward prices at 12:00-13:00 (aFRR down 301 PLN/MW/h), the hours of the
evening ramp and of the solar surplus.

![hour profile](docs/img/hour_profile.png)

**Depth.** Over the last 12 months PSE bought on average 192 MW of FCR in each direction, 452 / 411 MW of aFRR
up / down, 465 / 120 MW of mFRRd and 607 MW of RR per hour with demand in the basic procurement (the basis of the key
results and of section 4; mFRRd down is bought in 77% of hours and RR in 99%, so over all hours, the basis of the
dashboard's depth table, they average 92 and 600 MW), plus 10-60 MW per product in the supplementary procurement
(all hours). The offers cover aFRR only 1.34 times upwards and
1.46 times downwards (FCR about 2, mFRRd up 1.6, RR 2.4): aFRR, the product that pays most, is the thinnest market.
Offered aFRR up capacity grew from about 520 MW in mid-2024 to 540-740 MW in the months of 2026 and mFRRd up from
about 420 MW to 600-890 MW, so new supply is arriving, but it has not pushed prices down yet.

![market depth](docs/img/market_depth.png)


### 2. Revenue of a 1 MW battery

| Strategy and duration | Last 12 months | 2024 (from 14 Jun)* | 2025 | 2026 (to 22 Oct)* | Cycles per day, last 12 months |
|---|---:|---:|---:|---:|---:|
| Arbitrage only, 1 h | 207k | 203k | 169k | 231k | 1.39 |
| Arbitrage only, 2 h | 379k | 379k | 308k | 425k | 1.35 |
| Arbitrage only, 4 h | 630k | 621k | 498k | 710k | 1.21 |
| Reserves only, 1 h | 2,202k | 2,385k | 1,819k | 2,339k | 0 |
| Reserves only, 2 h | 3,172k | 3,493k | 2,598k | 3,359k | 0 |
| Reserves only, 4 h | 3,415k | 3,737k | 2,811k | 3,617k | 0 |
| **Stacking, 1 h** | **2,528k** | 2,676k | 2,046k | 2,695k | 0.57 |
| **Stacking, 2 h** | **3,299k** | 3,582k | 2,710k | 3,497k | 0.19 |
| **Stacking, 4 h** | **3,504k** | 3,791k | 2,866k | 3,712k | 0.43 |
| *Reserves chosen a day ahead:* | | | | | |
| Reserves only, 1 h | 2,048k | 2,113k | 1,694k | 2,185k | 0 |
| Reserves only, 2 h | 2,935k | 3,104k | 2,411k | 3,129k | 0 |
| Reserves only, 4 h | 3,151k | 3,317k | 2,603k | 3,360k | 0 |
| Stacking, 1 h | 2,196k | 2,187k | 1,754k | 2,375k | 0.57 |
| Stacking, 2 h | 2,985k | 3,111k | 2,464k | 3,190k | 0.19 |
| Stacking, 4 h | 3,091k | 3,266k | 2,555k | 3,299k | 0.43 |

\* Partial years as full-year equivalent (sum / days x 365); seasons missing from a partial year bias it. The
day-ahead baseline starts on 15 June 2024 (the first day has no previous day).

Where the stacked revenue comes from (share of the total, last 12 months):

| Duration | Arbitrage net of degradation | FCR | aFRR | mFRRd | RR |
|---|---:|---:|---:|---:|---:|
| 1 h | 1% | 37% | 39% | 20% | 4% |
| 2 h | 1% | 9% | 60% | 25% | 5% |
| 4 h | 2% | 4% | 62% | 26% | 5% |

- **For one price-taking battery, reserves are worth about nine times arbitrage.** The 2 h battery's arbitrage
  result (308k PLN/MW in 2025) is the same as in
  [bess-arbitrage-pl](https://github.com/kwwaleszczynski-del/bess-arbitrage-pl); with balancing capacity it is
  2.71 M PLN/MW in 2025 and 3.30 M in the last 12 months.
- **Stacking adds little on top of reserves only** (+4% for 2 h): when capacity pays this much, the battery keeps
  its energy for reserves and trades only to reposition its state of charge (0.19 cycles a day; for 4 h the
  arbitrage leg even loses money in 2025, -38k, because energy is bought to stay in the middle of the range).
- **Duration matters less than for arbitrage.** From 1 h to 4 h the stacked revenue rises by 39% (arbitrage +204%).
  A 1 h battery earns more than a third from FCR, which needs only 15 minutes of energy per MW; longer batteries
  move into aFRR and mFRRd, where one hour per MW and direction is assumed.
- **Without foresight the product choice costs 7-13%.** Perfect foresight picks, every hour, the product that pays
  most. Offering the previous day's allocation instead loses 7.0% (1 h), 7.5% (2 h) and 7.7% (4 h) of the
  reserves-only revenue and 13.1%, 9.5% and 11.8% of the stacked revenue in the last 12 months (8-14% over the whole
  period). A stacked allocation is tuned to its own day's state of charge and arbitrage, so it travels worse: for
  4 h, stacking with yesterday's allocation (3,091k) earns less than reserves only with yesterday's allocation
  (3,151k). A better forecast than persistence would recover part of the gap; rejected offers would widen it.

**How much the year matters.** Every month with at least 20 days is one observation of its calendar month (two or
three each, 28 in all); a synthetic year takes one observation of each calendar month, valued at its revenue per day,
and all 20,736 combinations are counted. PLN per MW per year:

| Strategy and duration | 5th percentile | Median | 95th percentile | Last 12 months | 2025 |
|---|---:|---:|---:|---:|---:|
| Arbitrage only, 2 h | 328k | 353k | 379k | 379k | 308k |
| Reserves only, 2 h | 2,729k | 3,007k | 3,294k | 3,172k | 2,598k |
| Stacking, 1 h | 2,159k | 2,378k | 2,603k | 2,528k | 2,046k |
| Stacking, 2 h | 2,841k | 3,123k | 3,414k | 3,299k | 2,710k |
| Stacking, 4 h | 3,009k | 3,305k | 3,611k | 3,504k | 2,866k |
| Stacking, 2 h, reserves chosen a day ahead | 2,573k | 2,831k | 3,092k | 2,985k | 2,464k |

The last 12 months lie in the upper half of the range, 2025 below its 5th percentile: 2025 had the lowest capacity
prices of the period. With 28 months the range describes how much the months that happened differ, not the
uncertainty of future years (fuel prices, the fleet and PSE's reserve dimensioning all change).

![revenue by month](docs/img/monthly_stack.png)

**Sensitivity** (2 h battery, last 12 months, PLN/MW/year):

| Case | Arbitrage only | Stacking |
|---|---:|---:|
| Base: RTE 87%, 30 PLN/MWh, FCR held 15 min, other reserves 1 h | 379k | 3,299k |
| Round-trip efficiency 80% | 341k | 3,287k |
| Round-trip efficiency 92% | 405k | 3,306k |
| Degradation cost 0 PLN/MWh | 406k | 3,303k |
| Degradation cost 60 PLN/MWh | 353k | 3,295k |
| Degradation cost 100 PLN/MWh | 321k | 3,291k |
| All reserves held for 15 minutes only | | 3,503k |
| FCR held for 30 minutes | | 3,268k |

Efficiency and degradation cost move arbitrage by -10% to +7% and by -15% to +7%, but the stacked revenue by less
than 0.4%: a battery that sells reserves hardly cycles. The energy rule matters more. If every reserve needed only
15 minutes per MW, the 2 h battery would earn 6% more (its reserves-only revenue, 3,415k, then equals that of a 4 h
battery under the one-hour rule), while 30 minutes for FCR costs 1%.

![sensitivity](docs/img/sensitivity.png)


### 3. Variant: aFRR activation energy

| 2 h battery, stacking, 11 Jul 2025 - 22 Oct 2026 (469 days) | PLN/MW/year |
|---|---:|
| Capacity payments, all products | 3,099k |
| of which aFRR capacity | 1,837k |
| aFRR activation margin, up | 66k |
| aFRR activation margin, down | 187k |
| **Activation margin, total** | **254k (+8%)** |
| Activation margin, activation prices winsorised at their 1st and 99th percentiles | 153k (+5%) |

On average 11% of the bought aFRR capacity was activated upwards and 12% downwards per quarter-hour (energy
activated on the European platform / (MW bought x 0.25 h)). With pro-rata activation the 2 h battery would deliver
about 561 MWh up and absorb 688 MWh down a year, and earn 254k PLN/MW/year on the energy, mostly from downward
activations at prices below the day-ahead price. The platform prices have extreme quarter-hours (aFRR down as low as
-45,862 PLN/MWh, aFRR up as high as 63,505 PLN/MWh): 30% of the margin comes from the best 0.1% of quarter-hours.
With both activation prices winsorised at their 1st and 99th percentiles (aFRR up 56 to 1,708, aFRR down -623 to
881 PLN/MWh) the margin is 153k. Month by month it ranged from 67k to 635k PLN/MW/year (median 215k, 16 months). The
margin is 87k for 1 h and 283k for 4 h (winsorised 41k and 177k). Real activation depends on the battery's own energy
bids, so this is a scale, not an estimate.

### 4. How many batteries fit?

**Market room.** MW bought per hour in the basic procurement over the last 12 months (hours with demand) and the
block of battery MW, bidding 0 into the published offer stack of every hour, at which the mean clearing price of
the product falls to half and to a tenth:

| Product | Mean MW bought | P5-P95 MW | Hours with demand | Mean price, PLN/MW/h | Battery MW: price halves | Battery MW: price / 10 |
|---|---:|---:|---:|---:|---:|---:|
| FCR up | 192 | 171-197 | 100% | 102 | 150 | 200 |
| FCR down | 192 | 171-197 | 100% | 88 | 150 | 200 |
| aFRR up | 452 | 400-628 | 100% | 196 | 225 | 475 |
| aFRR down | 411 | 394-485 | 100% | 161 | 150 | 400 |
| mFRRd up | 465 | 251-581 | 100% | 168 | 200 | 525 |
| mFRRd down | 120 | 47-200 | 77% | 75 | 75 | 200 |
| RR up | 607 | 139-1,123 | 99% | 99 | 425 | 900 |

For FCR the last column follows from the construction: 200 MW bidding zero is more than the 171-197 MW PSE buys,
so the battery block takes the whole demand and sets the price to zero. Together the upward products buy about
1.7 GW and the downward ones about 0.7 GW per hour. One battery MW can be
sold upwards and downwards at the same time, so 0.7-1.7 GW of batteries could in principle take over all of it, but
prices collapse long before: a few hundred MW halve every product. Cutting the published offer stacks at the MW
bought reproduces the published clearing price within 0.01 PLN in every hour for FCR, aFRR and mFRRd and in
92.4% for RR (RR demand is set together with the other reserves), so the stacks are a sound basis.

![saturation](docs/img/saturation.png)

**A fleet of stacking batteries** (identical 2 h batteries, PLN per MW per year, last 12 months; "settled": the
fleet's averaged offers paid the prices they set; "gain of a deviating battery": what one battery could still earn
by re-optimising at those prices; "all switch at once": every battery jumps to that best response together):

| Fleet | Revenue, settled | Last four iterations | of which reserves | Arbitrage net | Change vs. a lone battery | Gain of a deviating battery | All switch at once | Cycles per day |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| one price-taker | 3,299k | | 3,275k | 24k | | | | 0.19 |
| 250 MW | 1,795k | 1,791k-1,800k | 1,747k | 48k | -46% | 99k | 1,365k-1,380k | 0.22 |
| 500 MW | 1,308k | 1,299k-1,313k | 1,215k | 93k | -60% | 122k | 667k-687k | 0.34 |
| 1,000 MW | 905k | 896k-920k | 715k | 191k | -73% | 74k | 350k-361k | 0.63 |
| 2,000 MW | 611k | 602k-626k | 338k | 272k | -81% | 47k | 305k-310k | 0.97 |
| 4,000 MW | 486k | 478k-495k | 154k | 332k | -85% | 22k | 337k-340k | 1.23 |
| *arbitrage only* | *379k* | | | *379k* | | | | |

The first few hundred megawatts take most of the value. 250 MW of batteries cut the stacking revenue per MW by 46%,
1 GW (about what PSE expected to be connected in 2026) by 73%. With 4 GW the mean clearing prices of the upward
products fall from 99-196 to 30-49 PLN/MW/h, the reserve income per MW is 5% of what a lone battery earns, and the
fleet goes back to arbitrage (1.23 cycles a day): 486k per MW, 28% more than arbitrage alone. Arbitrage prices are
kept as observed; gigawatts of batteries would also compress the day-ahead spreads, so the large-fleet numbers are
optimistic.

How the fleet is settled matters. If every battery switches to the same best response at once, identical
price-takers flood the same products and crash their prices: revenue falls to 1,365k-1,380k at 250 MW and below
arbitrage alone from 1 GW on, a herding outcome that no battery would choose, so it is a lower bound rather than a
forecast. The averaged offers are closer to an equilibrium: after twelve iterations a single battery could still
gain 5-9% by deviating, and the settled revenue moves by up to 4% over the last four iterations, so the table is
near, not at, an equilibrium. (An earlier version of this model paid each battery's new best response at the prices
of the averaged offers, i.e. prices set by offers it did not make; it gave 2.00 M, 1.51 M, 1.03 M, 0.66 M and 0.51
M for 250 MW to 4 GW.) The convergence log is in [`results/fleet_convergence.csv`](results/fleet_convergence.csv).

### 5. Capacity market layer

| Main auction (delivery year) | Closing price, PLN/kW/year | KWD batteries | Capacity revenue, PLN/MW/year |
|---|---:|---:|---:|
| 2029 (auction of 12 Dec 2024) | 264.90 | 61.30% | **162k** |
| 2030 (auction of 11 Dec 2025) | 465.02 | 13.39% | **62k** |

The de-rating factor of batteries in the main auctions fell from 96.11% (delivery years 2025 and 2026) and 95.00%
(2027, 2028) to 61.30% (2029) and 13.39% (2030), so a new battery's capacity contract is worth less than half of
what it was a year earlier even though the clearing price rose by 76%. The regulations set one KWD for all
batteries regardless of duration (for 2030 together with pumped storage), so the layer is the same per MW for 1 h,
2 h and 4 h and halves per MWh with each doubling of duration. Next to the stacked revenue of a lone 2 h battery
(3.30 M) the 2030 layer adds 2%; next to arbitrage alone (379k) 16%.

Sources: the auction parameter regulations and the URE announcements of results, read on 22 October 2026
(**to be verified**, parameters change every auction).

<details>
<summary>Capacity market sources</summary>

The ministerial regulations on auction parameters
[Dz.U. 2020 poz. 1355](https://api.sejm.gov.pl/eli/acts/DU/2020/1355/text.pdf),
[2021 poz. 1480](https://api.sejm.gov.pl/eli/acts/DU/2021/1480/text.pdf),
[2022 poz. 1690](https://api.sejm.gov.pl/eli/acts/DU/2022/1690/text.pdf),
[2023 poz. 1561](https://api.sejm.gov.pl/eli/acts/DU/2023/1561/text.pdf),
[2024 poz. 1154](https://api.sejm.gov.pl/eli/acts/DU/2024/1154/text.pdf) and
[2025 poz. 1066](https://api.sejm.gov.pl/eli/acts/DU/2025/1066/text.pdf) (par. 10 pkt 9 of each), and the
announcements of final results by the President of URE,
[No. 02/2025](https://www.ure.gov.pl/download/9/15112/Ostateczneogloszeniewynikowaukcjiglownejna2029.pdf) (2029) and
[No. 1/2026](https://www.ure.gov.pl/download/9/15928/InformacjaPrezesaUrzeduRegulacjiEnergetykiNr12026.pdf) (2030).

</details>

## Limitations

- **Perfect foresight, price-taker.** Each day is optimised with all prices known, including which product pays
  most in each hour; the battery's own offers do not move prices (except in the saturation model). The
  persistence baseline removes the foresight of the capacity prices but not of the day-ahead prices, assumes every
  offer is accepted and uses a naive forecast; a real operator's forecast would be better than persistence, its
  bids would sometimes be rejected.
- **Activation energy ignored in the state of charge.** The optimiser keeps energy available for activations but
  does not simulate them; the activation variant prices aFRR energy ex post with pro-rata activation, while a real
  battery is activated according to its energy bids (merit order on the European platform).
- **Rules.** The one-hour energy requirement for aFRR, mFRRd and RR is an assumption (no explicit value in the
  WDB). Qualification, metering, availability penalties, the supplementary procurement and imbalance settlement are
  not modelled. The 2026 changes (price caps, competition criterion, mFRR platform, daily offer limits) apply only to
  the last months of the data or are still to come.
- **Saturation model.** Static offer stacks, fixed demand, products cleared one by one, identical batteries bidding
  zero, no effect on energy prices. Real markets adapt (thermal units withdraw, prices fall more gradually, PSE
  changes the dimensioning), so the curves show the direction and scale, not a forecast.
- **Capacity market.** The layer uses the two most recent main auctions and the KWD of the auction regulations;
  contract terms, the obligation to deliver in stress events and penalties are not modelled.
- **Short history.** 28 months, one full calendar year (2025). Reserve prices depend on the fuel prices, the
  thermal fleet and the dimensioning of reserves, which all change.

**Not investment advice.** The results are upper bounds from a simplified model on historical public data; they
are not a forecast of revenues of any project and must not be used as the basis of an investment decision.
Market rules change often and need to be checked against current sources.

## Data source and terms of use

All market data are public reports of **PSE S.A.** (Polskie Sieci Elektroenergetyczne, the Polish transmission
system operator), downloaded from the reports API `https://api.raporty.pse.pl/api` without a key (reports listed
in [Data](#data)). They are used under the PSE conditions for re-using public sector information, with this
attribution:

> Information obtained from www.pse.pl (PSE S.A. reports `rce-pln`, `csdac-pln`, `cmbp-tp`, `mbp-tp`, `cmbu-tu`,
> `mbu-tu`, `popmb-rmb`, `eb-rozl`, `crb-rozl`), state as of 3 December 2026 (business dates to 22 October 2026).
> The information has been processed in whole or in part: aggregated to monthly and annual statistics, combined
> across reports and used in optimisation and market models. It is not an official PSE publication.

The repository contains no raw PSE data, only derived statistics in `results/` and `docs/`.

<details>
<summary>Terms of use in full</summary>

PSE publishes conditions for re-using public sector information
([www.pse.pl, BIP, "Ponowne wykorzystywanie informacji sektora publicznego"](https://www.pse.pl/bip/ponowne-wykorzystanie-informacji-publicznej),
checked on 22 October 2026; the entry was last changed on 14 October 2026).
They allow commercial and non-commercial re-use of information published on www.pse.pl free of charge, on
condition that the user names the source and the date the information was obtained, removes the PSE logo, and,
when the information has been processed, tells recipients that it was changed and how, without misleading them.
PSE accepts no liability for processed information and notes that some materials may be protected by copyright or
database rights. These conditions are written for www.pse.pl; this project applies them to the reports API of the
same operator.

Legal and regulatory sources quoted above (the WDB and its explanatory notes by PSE, the capacity auction
parameter regulations in Dziennik Ustaw, the URE announcements of auction results, the ACER decision) are cited,
not redistributed.

</details>

## Usage

```bash
python -m venv .venv
.venv/Scripts/python -m pip install -e ".[dev]"      # Linux/macOS: .venv/bin/python

python -m bess_stack fetch                            # download the PSE series into data/ (~26 MB; the offers take ~45 min)
python -m bess_stack report                           # results/, docs/img/ and docs/index.html (~30 min on 12 cores)
python -m bess_stack report --offline --today 2026-12-03 --end 2026-10-22    # rebuild this snapshot
python -m bess_stack report --quick                   # no sensitivity runs, fleets 0 and 1,000 MW only
pytest -q                                             # synthetic data, no network
```

```
src/bess_stack/
  pse_api.py          PSE series through pse-opendata, data status
  optimizer.py        daily MILP: arbitrage + capacity in seven products with SoC reserve
  backtest.py         day-by-day runs in parallel processes, annualisation
  market.py           capacity prices, hour profiles, depth, correlation, trend
  activation.py       variant: aFRR activation energy on top of the capacity payment
  saturation.py       offer stacks, clearing with a battery block, fleet equilibrium
  capacity_market.py  auction prices and KWD with sources
  analysis.py         one pass of everything above
  figures.py          README figures (matplotlib)
  dashboard.py        static HTML page (Plotly.js), light and dark theme
  cli.py              fetch | report | dashboard
```

**GitHub Pages.** `docs/` holds a committed snapshot of the dashboard, so Pages can serve it directly
(Settings > Pages > Deploy from a branch, `main`, `/docs`). To keep it up to date, switch the Pages source to
GitHub Actions and set the repository variable `DASHBOARD_SCHEDULE` to `on`: the workflow
[`dashboard.yml`](.github/workflows/dashboard.yml) then downloads the new data and rebuilds the page every Monday
(it can also be started by hand). The schedule is off by default.

## License

Code: MIT, see [LICENSE](LICENSE). Data: PSE S.A. public reports, see [Data source and terms of use](#data-source-and-terms-of-use).
