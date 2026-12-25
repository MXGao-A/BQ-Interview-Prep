# Electronic trading interview practice

[Back to the main question bank](../README.md)

Twenty short answers for speaking practice, each with a follow-up. The last section contains questions for traders, researchers, engineers and managers. These are practice prompts, not a record of an employer's interviews.

## How to practise

1. Read the question and three cues. Close the answer and speak for 45 to 75 seconds.
2. Answer the follow-up in one or two sentences. If you need a number you cannot verify, explain how you would measure it.
3. Record one more take using different words. For a past event, name your individual contribution and give the team credit for the shared outcome.

Use the competition examples as alternative angles on one story. Avoid repeating that story in the same round. The situation questions use conditional language. Do not present them as incidents you handled. Keep client details, internal systems and application correspondence private.

| Practice | Focus |
| --- | --- |
| 01–04 | Motivation and role fit |
| 05–08 | Disagreement, influence and research judgment |
| 09–12 | Ambiguity, communication and learning |
| 13–16 | Deadlines, integrity, incidents and client outcomes |
| 17–20 | Feedback, contribution and closing |

## 01 · Tell me about yourself.

*Sydney · Columbia · two types of data · fill decision*

<details>
<summary>Practice answer and follow-up</summary>

I’m studying financial engineering at Columbia. Before that, I studied finance and data science at the University of Sydney. I’ve worked on equity return prediction and on trade and order data from Chinese equities. That combination got me interested in what happens between a model’s prediction and an actual fill. If I want to buy, should I pay the spread now or wait in the queue? I’d like to work on decisions like that in electronic trading.

**Which experience is closest to this role?**

Working with order and trade messages. It taught me to ask what the market looked like at the exact time a decision could have been made.

</details>

## 02 · Why electronic trading?

*Reference price · missed fill · shortfall*

<details>
<summary>Practice answer and follow-up</summary>

In equity research I could test an idea at a reference price. A real order might never trade there. Suppose the price starts moving up while my bid is waiting. The orders I miss could be the ones I most wanted to fill. I like that electronic trading gives me a way to measure that effect. I can compare execution rules, look at what happens after a fill, and ask which rule serves the client better.

**What would you measure first?**

I’d use implementation shortfall against a benchmark agreed with the client, include unfilled quantity, and break the result down by urgency and liquidity.

</details>

## 03 · Why Barclays?

*Model · reliability · test*

<details>
<summary>Practice answer and follow-up</summary>

The role description puts quantitative modelling alongside the reliability of trading systems. That combination appeals to me. In my own equity work, a change in the trading cost assumption could change the conclusion. At Barclays I want to learn how a team checks an execution idea against market data, gets feedback from traders and engineers, and decides whether it is safe to use. I could contribute by building a clear baseline and testing where a proposed change breaks down.

**Why this programme specifically?**

I’m looking for work where a model has to support a trading decision and where someone can challenge both its assumptions and its implementation.

</details>

## 04 · Why Hong Kong and why a client-facing markets business?

*Asia · urgency · impact*

<details>
<summary>Practice answer and follow-up</summary>

My work with Chinese equity data gave me a reason to keep learning about Asian markets. Hong Kong is a place where I’d like to build that career. On the client side, two clients buying the same stock can reasonably want different executions. One cares most about finishing quickly and another about limiting market impact. I’d enjoy working out how to translate those priorities into a measurable objective and explain the trade-off.

**Would you apply the same rule in every market?**

I’d start by checking tick sizes, auctions, queue rules and trading hours. Then I’d test the rule in each market with local data.

</details>

## 05 · Tell me about a disagreement with a teammate.

*Sensitivity · comparison · agreement*

<details>
<summary>Practice answer and follow-up</summary>

In the IMC trading competition, a teammate had an options strategy with a promising backtest. I was concerned that small changes to the window and threshold could reverse the result. I acknowledged what looked good, then showed how the result changed across settings. I also built a comparison using a fitted volatility smile. That gave us two ideas to discuss on the same criteria. We agreed on a direction, and I learned to bring a test and an alternative when I challenge a result.

**What part was yours?**

I checked the sensitivity, built the smile-based comparison and explained it to the team. The overall competition result belonged to the whole team.

</details>

## 06 · How have you influenced a decision without formal authority?

*Shared criterion · evidence · fresh test*

<details>
<summary>Practice answer and follow-up</summary>

During the IMC trading competition, I had no formal authority to choose the options model. The useful step was to make the disagreement specific. Would we still prefer the strategy if we changed the lookback window slightly? I showed the comparison and explained why the alternative had a clearer link to option prices. We were able to focus on the evidence. Next time I would agree on the evaluation criteria before seeing any backtest.

**What if your teammate still disagreed?**

I’d ask what outcome would change each of our minds and reserve a fresh test for that decision.

</details>

## 07 · Tell me about a result that challenged your intuition.

*Micro caps · cost · capacity*

<details>
<summary>Practice answer and follow-up</summary>

In my US equity project, the smallest stocks looked especially promising when I ranked the signals by their correlation with future returns. But when I applied a high trading cost assumption to the micro-cap portfolio, the simulated excess return turned negative. I had to narrow the claim. A useful ranking signal can still be too expensive to trade. My next step would be to replace flat cost assumptions with estimates tied to spread, trade size and liquidity.

**Was that a realized loss?**

No. It was a backtest under a cost scenario. I’d need execution data before making a claim about realized costs.

</details>

## 08 · Tell me about a limitation in your own research design.

*Timing · exploratory · new sample*

<details>
<summary>Practice answer and follow-up</summary>

In my equity study I added a small-cap test after I had already seen the large-cap results. That made the comparison informative, but it limited what I could call an independent test. I documented that limitation. If I ran the study again, I’d specify the universes and cost rules up front and leave an untouched period for the final comparison. I’d also keep a record of every specification I tried.

**Can you fix that just by relabeling a period as out of sample?**

No. Once a result has influenced a decision, renaming the period cannot restore independence. I’d need fresh data or a genuinely untouched sample.

</details>

## 09 · Describe a time you dealt with an ambiguous result.

*Volatility proxy · reversal · caution*

<details>
<summary>Practice answer and follow-up</summary>

I compared volatility forecasts on Chinese equity data. At a longer horizon the model ranking changed depending on the proxy I used for realized volatility. Since true volatility is unobserved, the choice of proxy mattered. I compared the rankings across proxies and reported where they disagreed. I would be cautious about recommending a single winner from that result. I’d first ask whether the model improves the trading decision we actually care about.

**What could make a proxy misleading?**

A daily high-low range may miss moves between observations. A persistent difference in scale can affect the ranking of forecasts.

</details>

## 10 · Explain a technical finding to a trader in plain English.

*Recommendation · size · next step*

<details>
<summary>Practice answer and follow-up</summary>

I’d say, “The signal sorts the stocks reasonably well, but the names with the biggest expected moves can also be expensive to trade. In one of the higher-cost simulations, that cost used up the entire advantage. Before we increase order size, I’d like to compare the expected gain with the spread and impact for an order of that size.” Then I’d ask which order sizes and deadlines matter to the trader.

**What if the trader has only ten seconds?**

The ranking looks useful, but costs can wipe it out. I’d check the cost at the intended size before scaling up.

</details>

## 11 · What is one weakness you are working on?

*Too much detail · decision first · feedback*

<details>
<summary>Practice answer and follow-up</summary>

I sometimes start an explanation with too many details. When I’m thinking through a model, I want to explain every assumption, and that can make the main point hard to follow. I’m practising a simpler structure. I give the decision first, then the evidence and one limitation. For example, I’d say that execution costs can change the ranking of two strategies before I explain how I estimated those costs.

**How would you know you are improving?**

I’d ask a listener to repeat the recommendation and the main risk after thirty seconds. If either is unclear, I need to simplify it.

</details>

## 12 · Tell me about a time you had to learn a new method quickly.

*Smile · residual · spread*

<details>
<summary>Practice answer and follow-up</summary>

During the IMC competition, I needed a way to compare options across strikes. I used a quadratic fit to describe how implied volatility varied with moneyness. I then looked at the difference between the observed and fitted values and compared that approach with the existing strategy. It gave us a practical way to discuss relative pricing. I also learned that a fitted curve is only a starting point. A deviation can reflect stale quotes or an expensive spread.

**How would you validate it with more time?**

I’d fit only on available observations, check residuals on later quotes, and compare any apparent edge with the cost of trading both sides.

</details>

## 13 · How do you handle competing deadlines?

*Dependencies · scope · checkpoint*

<details>
<summary>Practice answer and follow-up</summary>

I’d start by asking which deadline affects a live decision and who depends on my work. If a trader needs a data check this morning and a research comparison is due tomorrow, I’d confirm the scope of the data check first. I’d give the research owner a revised checkpoint, deliver the smallest useful result, then return to the deeper analysis. If both tasks are critical, I’d raise the conflict early with a recommendation.

**What would you cut first?**

I’d cut extra variants and presentation polish before cutting a correctness check or a risk control.

</details>

## 14 · A senior colleague asks you to omit a poor test period. What do you do?

*Reason · full record · review*

<details>
<summary>Practice answer and follow-up</summary>

I’d ask why that period might be unrepresentative. A documented feed failure is different from a period in which the model lost money. I’d keep the full result, show any justified exclusion separately and record the rule. If the proposed presentation would mislead a client or a decision-maker, I’d raise it through the appropriate review channel before it went out.

**What if the result is due in ten minutes?**

I’d send the validated result with a clear caveat or ask to delay the claim. A deadline doesn’t make an unsupported conclusion reliable.

</details>

## 15 · A trader reports strange fills after a release. What is your first move?

*Escalate · contain · reproduce*

<details>
<summary>Practice answer and follow-up</summary>

I’d confirm which orders and clients might be affected and notify the responsible trader and system owner immediately. I’d follow the incident procedure and ask the authorized owner to consider pausing or rolling back the affected change. I’d preserve timestamps, order IDs and logs. Once the immediate risk is contained, I’d compare the event sequence with a known-good run and help build a regression test.

**What do you say before you know the cause?**

I’d separate what we have observed from what we suspect, state the affected scope we know so far and give a time for the next update.

</details>

## 16 · A client says execution was poor even though VWAP looks good. How do you respond?

*Objective · missed quantity · benchmark*

<details>
<summary>Practice answer and follow-up</summary>

I’d ask what the client wanted to achieve and when the decision was made. An order can beat market VWAP on the shares that filled while missing a large part of a rally on the remaining shares. I’d reconstruct the order timeline, compare arrival price, completion and shortfall, and separate market movement from what we can reasonably attribute to execution. I’d explain the evidence and agree on a benchmark for the next order.

**Would you promise better execution next time?**

I’d explain the proposed change, the risk it introduces and how we would evaluate it. I wouldn’t guarantee a market outcome.

</details>

## 17 · How would you respond to critical feedback on your code?

*Smallest case · time direction · retest*

<details>
<summary>Practice answer and follow-up</summary>

I’d ask for the smallest input that shows the problem. Suppose my reviewer says a time join can use a future quote. I’d make a case with one quote before a trade and another just after it. Then I’d check the time direction, symbol and tolerance, add a test and ask the reviewer to verify the intended behavior. I’d also check which earlier results depended on the same join.

**What if the reviewer is wrong?**

I’d walk through the timestamps together. If the code is correct but easy to misread, I’d still improve the test or the naming.

</details>

## 18 · How would you prioritize your first few weeks on the desk?

*One order · baseline · deliverable*

<details>
<summary>Practice answer and follow-up</summary>

I’d first ask the team to walk me through one order from submission to execution, including the timestamps and risk checks. Then I’d try to reproduce an existing metric on a small, approved sample. Once the numbers reconcile, I’d take one narrow question, such as how fill rates vary with queue position, and agree on a baseline and a review date. That gives the team a way to check my work early.

**What would you hand over?**

A reproducible calculation, a few edge-case tests, the data definitions and a short note explaining when the result should be trusted.

</details>

## 19 · What would you bring to this team?

*Two scales · assumptions · gap*

<details>
<summary>Practice answer and follow-up</summary>

I can bring experience working with equity data at two different scales, from individual market events to cross-sectional return forecasts. One habit I’d bring is asking how a research result changes when we change the way we measure it. I saw that in both trading cost tests and volatility forecasting. I’m still learning how a live execution desk makes decisions, so I’d start by making my calculations easy for a trader or engineer to challenge.

**What is the biggest gap in your experience?**

Owning decisions in a live execution environment. Research has taught me how to investigate a result. I want to learn how the team monitors and responds when real orders are involved.

</details>

## 20 · Why should we choose you for an electronic trading internship?

*Question · evidence · client impact*

<details>
<summary>Practice answer and follow-up</summary>

I’m comfortable moving between a market question and a testable piece of code. In my equity work, the question was whether a signal would survive trading costs. In this role, I’d like to apply that same discipline to whether an execution change helps a client after we account for missed fills and impact. I can contribute careful analysis, explain what the evidence supports and take feedback quickly when a test exposes a problem.

**What would a successful internship look like to you?**

I’d like to leave the team with one analysis or tool they trust enough to reuse, and be able to explain the decision it improved.

</details>

## Questions for the interviewer

Pick one question tied to the conversation and one backup. Skip anything already answered. Ask about general decision processes without requesting proprietary settings, positions or client information.

### Trader

- **When a client asks for a faster execution, which trade-off is hardest to explain?** If they mention impact, ask how they assess urgency before the order starts.
- **What would make you intervene in an algo that is tracking its benchmark but filling slowly?** Ask which signals would change their mind.
- **Where have you seen a sensible execution rule behave differently across Asian markets?** Ask what they would have an intern check first.

### Quant

- **When you evaluate a change in routing, how do you distinguish the effect of the change from differences in the orders you receive?** Ask how they would choose a comparison group.
- **What is one metric you would always look at alongside fill rate?** Ask for a case where the two metrics pointed in different directions.
- **What type of market regime is hardest to represent in an execution backtest?** Ask how they stress-test that assumption.

### Engineer

- **What kinds of replay or testing give your team confidence in a change to order handling?** Ask how they test a recovery scenario.
- **Where is it worth spending more latency to gain a stronger control or better observability?** Ask which parts an intern can learn about early.
- **How do researchers and engineers agree on the meaning of a timestamp or an order state?** Ask how a disagreement is turned into a test case.

### Manager

- **What would you hope an intern could explain independently by the midpoint of the programme?** Ask what a strong first deliverable looks like.
- **Can you share an example of a question from a trader that became a useful intern project?** Ask which part the intern owned.
- **When a project produces a negative result, what makes the work valuable to the desk?** Ask what the team would want documented.

## Public background for rehearsal

- [Barclays early careers process](https://search.jobs.barclays/internship-graduate-application)
- [Barclays values and mindset](https://search.jobs.barclays/en/about-us)
- [US equity research and limitations](https://github.com/MXGao-A/us-equity-signal-research)
- [Volatility forecast evaluation](https://github.com/MXGao-A/vol-forecasting)

Before using a project example, reproduce the relevant comparison, be able to describe your exact contribution, and keep exploratory results separate from independent validation.
