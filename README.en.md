# Quo Vadimus — "Where are we going."

[Deutsch](./README.md) · **English**

Quo Vadimus is an interactive map of possible social and economic developments. Each directed edge explains how a change in one quantity might affect another. Its sign gives the direction of the effect. Its color indicates the assessment of the evidence or a mathematical definition.

The revised **V0.5** has 62 nodes and 135 signed edges. 99 edges include a source reference. The version menu still provides access to V0 through V0.4. The map also works as a local HTML file. [Open the map](https://3lc4pt41n.github.io/quo-vadimus/quo-vadimus.html) · [HTML file](./quo-vadimus.html)

## What the system explores

Automation and medical progress can create wealth. Whether households benefit depends in part on employment, ownership and social policy. If housing costs rise or earnings become less predictable, people may feel less secure even as the economy grows. The map asks when those experiences might change the scope of solidarity, political decisions and international cooperation.

## Comparing France and Germany

At the end of 2025, government debt stood at 115.7% of GDP in France and 62.8% in Germany. The case study traces how French budget decisions can affect activity across the border. [Open the case study on the map](./quo-vadimus.html#case=FR-DE) · [Eurostat, 2025 government finance figures](https://ec.europa.eu/eurostat/en/web/products-euro-indicators/w/2-21102026-ap)

- **Demand and German exports.** If France cuts spending on goods with a high import content, German suppliers may receive fewer orders. Germany exported €118.8 billion in goods to France in 2025. The value of orders lost through a particular budget cut remains unknown. [Destatis, trade in goods by country](https://genesis.destatis.de/datenbank/online/statistic/51000/table/51000-0003)
- **Joint investment.** If a French project partner lacks funding for its share, construction may be delayed. An EU grant can help fund the work. The Eurométropole de Strasbourg and the town of Kehl sponsored the extension of tram line D across the Rhine. Interreg IV contributed €2 million. The extension to Kehl railway station opened on 28 April 2017. [Grand Est regional audit office, section 4.4.1](https://www.ccomptes.fr/sites/default/files/2023-10/GER202018.pdf#page=18)

**TARGET as an indicator.** On 31 October 2026, the Bundesbank’s net position vis-à-vis the ECB was +€1,050.4 billion and the Banque de France’s was −€222.7 billion. These balances reflect payments across the system and cannot be assigned to any single pair of countries. Deposit flows, sovereign yield spreads and monetary policy operations help interpret possible signs of financial stress. [ECB monthly observations for both countries](https://data-api.ecb.europa.eu/service/data/TGB/M.DE+FR.N.A094T.U2.EUR.E?startPeriod=2026-10&endPeriod=2026-10&format=csvdata) · [ECB guide to TARGET balances](https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/target-balances.en.html)

## How much reaches whom?

The map distinguishes three quantities for the same region, period and population group, for example the bottom 90 percent by income.

| Quantity | Meaning |
| --- | --- |
| `SURP` · Surplus | How much additional real value is available for distribution? |
| `DIST` · Share | What proportion of that value reaches the group? |
| `GAIN` · Material gain | How much reaches the group in real terms? This is surplus multiplied by share. |

A group receiving 20 percent of 100 units gets 20 units. If total surplus rises to 150 at the same share, the group gets 30. If it still gets 20, its share falls to about 13 percent. The two edges from `SURP` and `DIST` to `GAIN` are therefore marked **definition**. For the next step (`GAIN → SEC`), experiments with regular cash payments provide evidence on how recipients assess their financial security.

The distribution control changes `DIST` while holding total surplus constant. Market power, worker ownership and international coordination can influence that share. Select their nodes to explore the mechanisms. The map also distinguishes political pressure for protection (`PRESS`) from implemented protection (`Dp`), which rises when funded policies actually reach households.

## Try the map

1. Find a node using search or select it on the map. **Causes** and **Effects** highlight the quantities connected to it. Select an edge to read its mechanism and any source references.
2. Open **Analysis** and set the distribution share to **more broadly shared** or **more concentrated**. Under **Effect on**, choose a target such as implemented social protection (`Dp`). Use **Read mechanisms** to inspect the steps and **Show on map** to follow a path.
3. Try a filter. Each eligible path visits a node at most once. The map shows a shortest example for each possible direction. If both ↑ and ↓ are possible, the net effect is open. Even where all paths agree on direction, their strength, timing and likelihood remain unknown.

## Feedback and countervailing forces

The **utopia route** traces how a broader share of the surplus might increase material gains and perceived security. If solidarity extends to more people, international rules and social protection may become easier to implement. The **dystopia route** traces how concentrated gains might interact with precarious work, social erosion and nationalist politics.

The current map contains **179 simple directed cycles**. The product of edge signs is reinforcing in 148 cycles and balancing in 31. This describes the connections. Claims about stable states, tipping thresholds or sustained oscillation would also require effect sizes and response times. Countervailing mechanisms are visible on the map. Labor shortages, for example, may soften displacement by automation even as some groups find it harder to enter an occupation.

## Two mechanisms and their evidence

- **Public debt and pressure for growth (`S4 → WZ`).** An effective interest rate above nominal GDP growth makes stabilizing the debt ratio harder. A sufficient primary surplus, with revenue exceeding spending before interest, can still stabilize the ratio. Italy’s 2021 fiscal plan explicitly prioritized growth through investment and reforms as a means of lowering its debt ratio. This supports a political response in this case. [Italian fiscal plan, p. V](https://www.dt.mef.gov.it/export/sites/sitodt/modules/documenti_it/analisi_progammazione/documenti_programmatici/nadef_2021/NADEF_2021.pdf#page=7) · [IMF guidance on debt dynamics, p. 53](https://www.imf.org/external/np/pp/eng/2013/050913.pdf#page=53)
- **AI and early careers (`A → ENT`).** Dallas Fed researchers observe fewer young US workers entering highly AI-exposed occupations. How much of this pattern comes from the automation of junior tasks remains open. This mechanism is rated plausible. [Dallas Fed study](https://www.dallasfed.org/research/economics/2026/0106)

## Evidence on pressure to pursue growth, economic growth and ecological degradation

The fifth review covered all 12 previously plausible edges connected to policy pressure to stabilize the debt ratio through growth (`WZ`), actual real GDP growth (`GROW`) or ecological degradation (`ECO`). Seven edges received their first citation. The growth measure, time horizon and geographical scope are stated where they matter to the finding.

| Classification | Count | Edges |
| --- | ---: | --- |
| Evidenced in the stated case | 5 | `S4→WZ`, `ECO→GROW`, `R→ECO`, `FIN→GROW`, `CYBER→GROW` |
| Plausible | 6 | `AUT→GROW`, `GROW→SEC`, `GROW→R`, `GROW→C`, `ECO→SEC`, `GROW→FIN` |
| Contested | 1 | `DEM→GROW` |

**When environmental damage affects output.** In regions with a warm climate, unusually intense heat during the hottest five days of the year reduced same-year real GDP growth per person. Some cold regions saw a short-run gain. The researchers used climate models to estimate the human contribution to extreme heat. The observed growth effects are specific to heat and local conditions. [Callahan and Mankin, Figs. 1–3](https://ccallahan45.github.io/pdfs/Callahan-and-Mankin-SciAdv-2022.pdf#page=2) · [Dell, Jones and Olken, Table 2](https://economics.mit.edu/sites/default/files/publications/120626%20Climate%20Published.pdf#page=2)

**A lower level of output can persist after growth rates recover.** In 2009 and 2010 real GDP grew more slowly in German counties more exposed to Commerzbank’s lending cuts. Growth rates subsequently converged, while the level of output in those counties remained lower through 2012. This supports the effect of a credit contraction on local growth. Whether growth itself creates financial fragility remains plausible. [German county study, Fig. 6](https://kilianhuber.github.io/website/huber_bank_crisis.pdf#page=21) · [International credit booms](https://www.nber.org/system/files/working_papers/w18379/w18379.pdf#page=22)

## Evidence on competition between jurisdictions, public budgets and social protection

The fourth review covered all 16 previously plausible edges connected to competition between jurisdictions (`LK`), public budget constraints (`FS`) and social protection. The map distinguishes public pressure (`PRESS`), the feasibility of funding benefits while remaining competitive (`T2`), benefits reaching households (`Dp`), and how well those benefits protect them financially (`SPROT`). Six edges received their first citation.

| Classification | Count | Edges |
| --- | ---: | --- |
| Evidenced in the stated case | 6 | `PRESS→Dp`, `T3→LK`, `FS→C`, `FS→SPROT`, `C→FS`, `MERC→LK` |
| Plausible | 8 | `C→PRESS`, `T2→Dp`, `S2→LK`, `LK→Dp`, `LK→DIST`, `E→LK`, `S4→FS`, `D→PRESS` |
| Contested | 1 | `S2→FS` |
| Speculative | 1 | `P→LK` |

**When competition constrains a policy decision.** LG Chem compared Polish and Chinese locations for a battery plant expansion. The European Commission used company records and a subsidy offer for the Chinese site to establish that Polish aid influenced the choice. This supports `MERC→LK` for competition over that investment. For `LK→Dp`, a US study compared counties with high interest costs that won a subsidized investment with those that lost the bid. Winners subsequently spent less per resident on health and public welfare than the comparison would predict. The spending data leave open whether individual households received less support. [Commission decision, recitals 65–77](https://publications.europa.eu/resource/cellar/161da0ac-91a0-11ef-a130-01aa75ed71a1.0006.01/DOC_1#page=12) · [US county study, Table 10](https://www.aeaweb.org/conference/2022/preliminary/paper/r8fiHAhR#page=64)

**When a budget constraint reaches households.** Tennessee restricted TennCare eligibility in 2005 because it could no longer fund the program on its existing terms. Counties where more people were exposed to the cuts subsequently saw larger declines in credit scores among the adults studied. This supports `FS→SPROT` for the financial protection provided by this insurance program. [Tennessee program records](https://www.medicaid.gov/Medicaid-CHIP-Program-Information/By-Topics/Waivers/1115/downloads/tn/TennCare-II/tn-tenncare-ii-pending-app-ext-req-12222015.pdf#page=19) · [Study using credit records](https://fraser.stlouisfed.org/files/docs/historical/frbatl/wp/frbatl_wp_2017-06a.pdf#page=30)

**When a demand reaches households.** In Idaho, 60.6% voted to expand Medicaid in a binding 2018 ballot initiative. The expansion provided coverage for about 94,600 people in December 2023. This supports `PRESS→Dp` in a case where voters could enact the reform themselves. Whether recipients experienced less financial distress is a separate question, tracked by `SPROT`. [Official vote](https://canvass.sos.idaho.gov/eng/ballot_questions/view/5913/) · [Idaho health department enrollment figures](https://healthandwelfare.idaho.gov/dhw-voice/dhw-director-dave-jeppesen-helping-implement-medicaid-expansion-was-one-my-first-and)

## Evidence on precarious work, radicalization and renationalization

The third review covered all 27 previously plausible edges starting or ending at employment or income insecurity (`C`), political radicalization (`D`) or renationalization (`E`). It added the first citation to 16 edges. Each edge explains whether the study examined individuals, firms or policy decisions. The table records the classifications at the end of the third review.

| Classification | Count | Edges |
| --- | ---: | --- |
| Evidenced in the stated case | 5 | `Bw→C`, `Dp→C`, `C→SOZ`, `ADL→C`, `FIN→C` |
| Plausible | 18 | `Bs→C`, `C→D`, `C→PRESS`, `D→E`, `E→C`, `T1→C`, `J→C`, `E→LK`, `P→E`, `C→SEC`, `GROW→C`, `FS→C`, `TRUST→D`, `C→FS`, `D→PRESS`, `ENT→C`, `MERC→C`, `MERC→E` |
| Contested | 3 | `SOZ→D`, `DIST→C`, `VAC→C` |
| Speculative | 1 | `P→D` |

**The political feedback loop.** After losing a job, Dutch panel respondents on average placed themselves slightly further to the left. Whether that brings someone closer to a political extreme depends on where they started. The UK’s withdrawal from the EU is documented. The contribution of political radicalization to that outcome remains open. All three edges in the `C→D→E→C` loop remain plausible. [Dutch panel study](https://eprints.lse.ac.uk/114285/1/Wiertz_Rodon_SER_2019_Political_Ideology_in_the_Face_of_Job_Loss_and_Unemployment.pdf#page=2) · [EU–UK Withdrawal Agreement](https://commission.europa.eu/strategy-and-policy/relations-united-kingdom/eu-uk-withdrawal-agreement_en)

**Why `DIST→C` is now contested.** With a fixed monthly payment, incomes in Stockton fluctuated less relative to their mean in the first year. In France, profit-sharing increased total compensation for lower-skilled workers. In the large firms studied, growth in pay including the profit share was slightly more volatile than wage growth alone. How regularly workers receive payments matters for income security alongside the group’s share of the surplus. [Stockton trial](https://link.springer.com/article/10.1007/s11524-023-00723-0) · [French profit-sharing study, section 6.2](https://www.nber.org/system/files/working_papers/w31804/w31804.pdf#page=35)

## Evidence on distribution, material gains and perceived security

The second review covered all 25 previously plausible edges starting or ending at the distribution share (`DIST`), material gains (`GAIN`) or perceived security (`SEC`). It added the first citation to 18 edges. The evidenced filter showed seven edges after this review. The table records the classifications at that time. The two inputs used to calculate `GAIN` are still classified as definitions.

| Classification | Count | Edges |
| --- | ---: | --- |
| Evidenced in the stated case | 2 | `GAIN→SEC`, `SPROT→SEC` |
| Plausible | 16 | `S2→DIST`, `LK→DIST`, `C→SEC`, `GROW→SEC`, `ECO→SEC`, `DIST→SOZ`, `MED→SEC`, `DIST→C`, `SEC→TRUST`, `MPWR→DIST`, `ADL→DIST`, `FUND→DIST`, `OWN→DIST`, `VAC→DIST`, `FIN→SEC`, `CYBER→SEC` |
| Contested | 2 | `SEC→P`, `AUT→SEC` |
| Speculative | 5 | `ORD→DIST`, `WZ→DIST`, `SOZ→SEC`, `EDU→DIST`, `Au→DIST` |

**What reaches a household.** In a randomized trial in two US states, people receiving higher monthly payments temporarily rated their finances more favorably. In Stockton, recipients were more confident they could cover an unexpected $400 expense before the pandemic. Later surveys found no statistically detectable difference on that measure. This supports `GAIN→SEC` for money actually received by the households studied. [Bartik et al., Table 10](https://www.nber.org/system/files/working_papers/w32784/w32784.pdf#page=61) · [West and Castro, Tables 6 and 7](https://link.springer.com/article/10.1007/s11524-023-00723-0#Tab6)

**What share reaches a group.** WorkAdvance increased participants’ average earnings in the US. Establishing `ADL→DIST` would also require knowing the total additional real surplus and how much of it accrued to the specified group of households. The edge remains plausible. [WorkAdvance long-term study](https://www.mdrc.org/work/publications/long-term-effects-sectoral-advancement-strategy)

**How far solidarity extends.** Findings for `SEC→P` depend on the groups being compared. In a field experiment with Thai rice farmers, tighter finances before the harvest did not strengthen favoritism toward their own village in cooperation games. Whether financial security generally broadens solidarity is therefore rated contested. [Boonmanunt and Meier, field experiment](https://docs.iza.org/dp12919.pdf#page=15)

## First review of the 19 edges originally classified as evidenced

The review covered all 19 edges classified as evidenced before the first review. Each now links to primary sources. At the time, the sources supported the direction of the effect in five cases. For 13, an essential step remained an assumption. For one edge, the direction itself was open. Each edge explains the finding, its scope and the remaining uncertainty.

| Area | Evidenced in the stated case | Reclassified as plausible |
| --- | --- | --- |
| Employment, social conditions and politics | Housing insecurity → perceived security (`HOU→SEC`) | `Bs→C`, `C→D`, `D→E`, `C→SOZ` |
| Taxation, public finances and demographics | Payroll charges → labor costs (`S2→L`), budget pressures → implemented social protection (`FS→Dp`) | `LK→Dp`, `S4→FS`, `DEM→S4`, `DEM→VAC` |
| Resources and environment | Subsidized electricity for pumps → groundwater extraction (`S2→R`) | `R→ECO` |
| Market power and international relations | Power politics → use of export controls in negotiations (`G→CHOKE`) | `MPWR→DIST`, `G→ORD`, `G→MERC`, `MERC→C` |

For housing insecurity, a US experiment gave randomly selected families in shelters priority access to a long-term rent subsidy. These families subsequently reported less financial distress. For distribution, the evidence stops at a different point. Industry studies measure a fall in the labor share as concentration rises. The share of surplus accruing to particular households after taxes and transfers remains an open question. [Family Options Study, Exhibit 3-12](https://www.abtglobal.com/sites/default/files/2024-09/Family-Options-Study-Full-Report.pdf#page=77) · [Autor et al. on the labor share](https://www.ddorn.net/papers/ADKPV-SuperstarFirms.pdf)

**Contested** is the link from a power-based international order to domestic autocratic concentration (`ORD→SYS`). Historical power shifts preceded both democratic transitions and authoritarian waves. The plus sign describes one possible scenario. [Gunitsky, From Shocks to Waves](https://doi.org/10.1017/S0020818314000113)

## Empirical mediators (evidence layer)

Observable quantities make individual assumptions easier to test. These include the housing cost burden (`HOU`), institutional trust (`TRUST`), market power (`MPWR`), the effectiveness of social protection (`SPROT`), access to adult education (`ADL`) and labor shortages (`VAC`). The detail panel includes research from Eurofound and the OECD on links involving these quantities.

## Version history

The following sections record how the scenarios evolved. The revised V0.5 updates several earlier links, labels and assessments of the evidence.

### V0.1 — what the loop census and the Reddit discussion added

The first outside round ([r/SocialDemocracy](https://www.reddit.com/r/SocialDemocracy/comments/1u19nlw/)) and a machine-run structural analysis changed the map in five places:

**Reinforcing feedback.** The V0.1 census found 178 simple cycles, 148 of them reinforcing. In that version, `LK→DIST→SEC→P→LK` linked competition between jurisdictions with distribution and security. The material pathway now goes through `GAIN`. Whether the system has multiple stable states cannot be inferred from that loop alone.

**The citizen-fund fork (`CFT→FUND`).** The most concrete new exit: a cash flow tax with domestic payroll deductible — a robot tax without having to define a robot; automating firms pay, employing firms shield themselves — feeds a broadly diversified citizen fund paying a universal dividend. Self-financing (bypasses `FS`), exit-resistant (domestic cash flow cannot flee), politically armored Alaska-style. Remaining lock: hegemon retaliation (`ORD→CFT`, contested).

**Economic democracy (`OWN`).** Worker-owned capital cannot flee — it sidesteps the location lock. But voice isn't ownership, and mandates get arbitraged via legal-form change (SE flight). Practicable as a financed option: worker right of first refusal, buyout fund (Marcora), co-op bank.

**The Bismarck loop.** V0.1 added `D→Dp` to represent the hypothesis that radicalization could prompt social reforms. The current model separates political pressure from measures that reach households (`D→PRESS→Dp`). An opposing funding channel (`C→FS`) tracks how an eroding wage base can limit what a government can finance.

**Counter-edges and evidence in 2026.** V0.1 proposed that cheaper goods improve security and labor shortages spread gains more widely. The current assessments of these pathways appear in the evidence review above. V0.1 also discussed the historical link between mass mobilization and progressive taxation (`G→DIST`, Scheve/Stasavage, contested). And three "contested" bright forks have become running empirics: the global minimum tax in force (side-by-side carve-out instead of collapse), CBAM live since 1 Jan 2026, SAFE/Readiness 2030 signed by 18 member states.

### V0.2 — the financial-externality engine

An outside round (r/wallstreetbets, the private-credit thesis) closed a real gap: the map had no node for **endogenous financial fragility**. Chain 4 models *public* debt (g vs. r), not private leverage and liquidity dynamics. New in V0.2: **`FIN` — debt-financed automation/asset bubble → boom-bust**, the **third externality engine** beside ecological (`ECO`) and social (`SOZ`) erosion. Shared signature: privatized gains, socialized losses, feedback onto everyone via `SEC`.

The new node added a financial channel alongside potential productivity gains. Rising asset prices can mimic real gains. A credit crunch can depress investment, employment and security. Alongside `AUT→FIN`, `FIN→GROW−`, `FIN→SEC−`, `FIN→C+` and the contested `FIN→DIST−`, the edge `GROW→FIN+` closed the Minsky loop. Its negative sign product identifies balancing feedback. Whether it generates oscillations also depends on factors such as response strengths and loan maturities. V0.2 counted **179 cycles (148 reinforcing, 31 balancing)**.

Evidenced, not speculated: IMF GFSR 2024 (five vulnerabilities, "bad PIK" = 57% of BDC PIK, >40% negative cash flow) and real gating in Q1 2026 (Blue Owl capped at 5%, Blackstone +$400m own capital, Cliffwater at 7%; Fed 6/2026 dot plot flips to a hike). Deliberately *not* turned into nodes, because below the abstraction level: PIK, synthetic PIK via DDTL, private-credit CLOs, mark-to-model/Level-3 opacity, liquidity mismatch — they live as detail in `FIN`'s `note`. Likewise out: "worse than 2008 / from 2027" is timing speculation, not wired.

### V0.3 — the broken career ladder

V0.3 added `ENT` to explore difficulty entering occupations as a possible effect of AI. While `B` concerns the employment of established workers, `ENT` describes whether young people can enter those jobs in the first place. The version linked barriers to entry with precarious work (`C`), social erosion (`SOZ`) and a smaller pool of future supervisors (`Au`). Labor shortages (`VAC`) might push in the opposite direction.

The current map rates the automation mechanism `A→ENT` as plausible. The evidence section above discusses the observed US employment pattern and its possible causes. `ENT` added no new cycle.

### V0.4 — a rival's economic statecraft

The map named the stage of power politics (`G` = "China/Taiwan…", `ORD` = power-based order, `SYS` = autocracy, `RES` = arms/prestige) but not the *economic weapons*. The lock `LK` was driven only *internally* (`S2`); an external subsidized rival was missing entirely, and the original **Autor China shock** (import competition → local job collapse) was wired nowhere — `MPWR` cites Autor only for *markups*, not the trade shock. New in V0.4: two nodes.

**`MERC` — subsidy & yuan undervaluation (China shock 2.0).** The external driver of `LK` *and* `C`: `MERC→LK+` (against a subsidized rival no go-it-alone matches → the lock bites harder), `MERC→C+` (deindustrialization of tradable sectors → precarization), `MERC→E+` (protectionist backlash → renationalization). Plus a **leak** like `AUT→SEC`: `MERC→SEC+ (contested)` — cheap subsidized goods raise the consumption floor *while* they destroy jobs. This version cited estimates of yuan undervaluation. The current review distinguishes observed trade effects from the contribution of exchange-rate policy.

**`CHOKE` — resource/supply-chain chokepoints (rare earths).** The **geopolitical analogue of `FIN`**: a throttle on the bright surplus engine. `CHOKE→AUT−` (automation/energy transition hang on magnets/chips a rival licenses → brakes the engine at the root), `CHOKE→T3−` (leverage over rules → coordination impossible), `CHOKE→ORD+` (demonstrated coercion entrenches the power order) and the counter-fork `CHOKE→BLOC+ (contested)` (can ignite European strategic autonomy — CRMA). The current edge links to both governments’ accounts of the role export controls played in the 2025 trade talks. The impact on individual shipments depends on the listed materials and on licensing decisions.

Both hang on `G` and close no new cycle — the loop census stays **179 (148 reinforcing, 31 balancing)**. Deliberately kept separate (price/trade weapon vs. supply weapon), as the map also separates `S2`/`LK`/`MPWR`.

### V0.5 — digital fragility (offense-dominance)

The map modeled AI so far as a labor force (`A→B`/`ENT`) and a surplus force (`A→AUT`), never as an *offensive* one. New in V0.5: **`CYBER` — digital fragility**, the fourth Janus face of `A` and the **third fragility engine** beside `FIN` (financial) and `CHOKE` (physical). The map-distinct claim none of the others carries: the entire bright surplus runs on a networked software substrate, and AI tips the offense-defense balance.

Deliberately *tight* — four edges: `A→CYBER+ (contested)` (AI drastically lowers the cost of offense — but also drives defense; the net sign is the crux), `CYBER→SEC−` (attackable infrastructure lowers perceived security — engine signature), `CYBER→GROW−` ('flash attacks' destroy capital, like `ECO`/`FIN→GROW`) and `CYBER→AUT−` (offense-dominance discounts the automation stack — digital twin of `CHOKE→AUT`). *Not* wired, to avoid dilution: the state weapon (carried by `G`/`ORD`/`CHOKE`), disinformation/deepfakes (a different mechanism, possibly its own node via `TRUST`), the financial cascade (carried by `FIN`).

Evidenced, not hype: Claude Mythos Preview (Anthropic, 7 Apr 2026) — thousands of zero-days (271 in Firefox, 181 with exploits), an autonomously cracked 17-year FreeBSD flaw, withheld because too powerful; General Rudd: NSA classified systems in an authorized red-team 'in hours, not weeks' (11 Jun 2026). The offense-defense balance is *contested* per CNAS — hence `A→CYBER` carries the sign risk and is a first-rate "which link don't you believe?" candidate. `CYBER` hangs on `A` and closes no new cycle — the census stays **179 (148 reinforcing, 31 balancing)**.

## Which link don't you believe?

The disagreement at the node is the engine. These are three assumptions I'd examine first.

1. **"AI makes jobs net-obsolete" (`A → B`, plausible).** Historically, automation rebuilt jobs rather than destroying them (the loom; ATMs → *more* bank tellers). If this edge flips, the first chain breaks at the root.

2. **"High tax wedge → fewer jobs" (`L → J`, contested).** Germany's low unemployment despite a high tax-and-contribution burden is the living counterexample. The employment elasticity is disputed.

3. **The substrate itself (the narrow moral circle, `P`).** If the circle demonstrably *widens* in good times (EU enlargement, global cooperation 1990–2010), then "narrow circle" is no law of nature but merely the stress mode — and the entire dark scenario is conditional, not destiny.

## Reading the map

- **Edge color** identifies mechanisms rated as evidenced, plausible, contested or speculative. The **definition** category marks the two mathematical inputs to material gains (`GAIN`).
- **Signs** show what happens as the source quantity increases. A plus means the target increases, a minus means it decreases. A curved return edge closes a highlighted feedback loop.
- **Node symbols** identify branches (◇), converging effects (◎), potential tipping points (★), constrained policy options (🔒) and premises (⊙).

The `NODES` and `EDGES` data objects hold the model's quantities and links. Each edge has a sign (`pol`), a mechanism in both languages and a classification (`conf`).

---

*Quo Vadimus is a question, not a verdict — it keeps utopia and dystopia open. If you disagree with the map at a concrete node, it has served its purpose.*
