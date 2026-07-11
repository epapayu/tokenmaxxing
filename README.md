\<div align="center"\>

# **🪙 Tokenmaxxing**

### **The field guide to enterprise AI's most expensive flex**

**Status** Term Coined Uber Microsoft Jensen Huang Updated

*A sourced explainer on the practice of treating AI token consumption as a productivity signal — and why, six months later, it's a line item CFOs are hunting down.*

\</div\>

---

## **🧾 The receipts**

Before the hot takes, the fact-check. These are the three claims this doc was commissioned to investigate:

| Claim | Verdict | What's actually true |
| ----- | ----- | ----- |
| Jensen Huang said a $500K engineer should burn $250K/year in tokens | ✅ **Accurate** | Said on the *All-In Podcast*, taped the last day of GTC 2026 (March 2026\) — but "burn" is the wrong verb. See [below](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-the-jensen-huang-doctrine). |
| Uber torched a full year's AI budget in \~4 months | ✅ **Accurate** | Confirmed by CTO Praveen Neppalli Naga to *The Information*, April 2026\. |
| Microsoft cut Claude Code spend "because of tokenmaxxing" | ⚠️ **Directionally right, officially denied** | Microsoft's stated reason is toolchain consolidation onto GitHub Copilot CLI. The trigger underneath it, per multiple reports, was token billing blowing straight through the division's annual budget. |

\[\!TIP\] **Tokenmaxxing** (n.): treating AI token consumption as a proxy for productivity — the belief that an employee or team burning more tokens must be doing more valuable work. [Wikipedia gave it an entry](https://en.wikipedia.org/wiki/Token_maxxing) in 2026, which tells you how far it traveled in a few months.

---

## **Contents**

* [What is tokenmaxxing?](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-what-is-tokenmaxxing)  
* [The Jensen Huang doctrine](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-the-jensen-huang-doctrine)  
* [Case study: Uber](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-case-study-uber-burns-4-months-of-runway-in-4-months)  
* [Case study: Microsoft & Claude Code](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-case-study-microsoft-and-the-quiet-claude-code-retreat)  
* [Also in the ledger](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-also-in-the-ledger)  
* [The trend](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-the-trend-mania-backlash-budget)  
* [What companies are actually doing](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-what-companies-are-actually-doing)  
* [My take: controlling tokenmaxxing](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-my-take-how-enterprises-should-actually-handle-this)  
* [Governance checklist](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-a-practical-governance-checklist)  
* [Glossary](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-glossary)  
* [Sources](https://claude.ai/chat/ff88e0d3-2cb6-4e0c-8b20-08c55ee7ff13#-sources--further-reading)

---

## **📖 What is tokenmaxxing?**

The word follows the internet's `-maxxing` pattern (looksmaxxing, chadmaxxing, moneymaxxing) — take a metric, optimize it past the point of sense. Applied to AI, it means burning tokens for the appearance of productivity rather than the substance of it, often because a leaderboard, dashboard, or performance review is watching.

The term went mainstream in **April 2026**, and the origin story is almost too on-the-nose: a Meta employee built an internal leaderboard called **"Claudeonomics,"** ranking roughly **85,000 employees** by monthly AI token consumption, complete with badges like *"Token Legend"* and *"Session Immortal."* The top individual consumer reportedly burned **281 billion tokens in a single month**; company-wide usage hit somewhere between **60 and 70 trillion tokens in 30 days**. Pragmatic Engineer calculated that at Anthropic's list API prices, that volume would run north of **$900 million** — illustrative math, not Meta's actual bill, since large buyers negotiate steep discounts and route a lot of that volume through their own Llama infrastructure. Once the numbers leaked, Meta deleted the leaderboard within days.

That single story did two things at once: it made "tokenmaxxing" a household word in tech circles, and it planted the seed of the backlash that defines the second half of this doc.

timeline  
    title The Tokenmaxxing Arc — 2026  
    section Setup  
        Dec 2025 : Microsoft gives \~5,000 engineers Claude Code, on the company's dime  
                 : Uber rolls Claude Code out across its \~5,000-engineer org  
    section Peak Mania  
        Mar 2026 : Jensen Huang floats $250K token budgets for $500K engineers at GTC  
        Apr 2026 : Meta's Claudeonomics leaderboard leaks — 85K employees, 60T+ tokens/month  
                 : Uber's CTO tells The Information the 2026 AI budget is already gone  
    section The Reckoning  
        May 2026 : Microsoft cancels most internal Claude Code licenses  
                 : Meta quietly deletes the leaderboard after backlash  
    section Correction  
        Jun 2026 : Tesla caps AI spend at $200 per engineer per week  
                 : Uber introduces tiered spending caps starting at $1,500/month  
        Jul 2026 : SemiAnalysis reports most enterprises have moved to budgeting, not maximizing

---

## **🎙️ The Jensen Huang doctrine**

Speaking on the *All-In Podcast*, recorded on the closing day of Nvidia's GTC 2026 keynote, CEO Jensen Huang laid out a thought experiment that's since been quoted in nearly every "tokenmaxxing" explainer written since. Take a software engineer or AI researcher paid $500,000 a year, he proposed — then ask them, at year's end, how much they'd spent on tokens. An answer of $5,000 would provoke a strong reaction from him. Anything short of $250,000 — half that engineer's salary — would leave him, in his own words, "deeply alarmed."

The nuance most headlines dropped: Huang isn't describing an engineer paying out of pocket. He's proposing tokens as a **fourth compensation lever**, layered on top of salary — a budget worth roughly half an engineer's pay, handed to them so they could be "amplified 10X," as he'd framed it days earlier during the GTC keynote itself — with heavy consumption expected as the return on that investment. He likened skipping AI tools to a chip designer insisting on paper and pencil over CAD software, and predicted a future where every engineer works alongside on the order of a hundred agents. Asked whether Nvidia spends roughly $2 billion a year on tokens for its own engineering org, Huang's answer was just: "We're trying to."

**Why it doesn't scale the way it sounds.** Coverage from R\&D World ran the actual labor-market math: the U.S. has about 4.4 million software engineers, and somewhere between 100,000–200,000 of them (2–5%) clear $500K in total comp — concentrated almost entirely at Nvidia, frontier AI labs, and a handful of hyperscalers. Apply Huang's 50%-of-salary ratio to the *median* U.S. software engineer (total comp roughly $190K) and a company would end up spending nearly as much on that person's tokens as on the person. Huang did add one telling caveat — that this is already standard practice at Nvidia itself. That's a real policy at a company with Nvidia's margins and talent density; treated as an industry-wide mandate, the math breaks almost immediately.

It is, however, undeniably effective marketing for the company that sells the compute those tokens run on.

---

## **🚕 Case study: Uber burns 4 months of runway in 4 months**

This is the case that made "tokenmaxxing" a CFO problem instead of a Twitter joke.

Uber rolled Claude Code out to its roughly 5,000-engineer organization in **December 2025**, and encouraged adoption aggressively — including, per multiple reports, internal leaderboards ranking teams by usage, the same incentive structure that broke Meta's numbers. Adoption followed the incentive:

| Month (2026) | % of engineers classified as active/agentic Claude Code users |
| ----- | ----- |
| February | 32% → 63% (monthly users) |
| March | 84% |
| April | 84–95% |

By **April 2026**, CTO Praveen Neppalli Naga confirmed to *The Information* that Uber had exhausted its entire planned 2026 AI budget — four months into a twelve-month plan, leaving him, in his words, "back to the drawing board." The tool wasn't misused — engineers pointed it at exactly the workloads it's built for: parallel agent execution, large-scale refactors, automated test generation. The result: roughly **70% of code committed at Uber now originates with AI**, and about **11% of live backend updates** ship from an agent with no human in the loop. Monthly per-engineer cost ran **$150–$250 on average**, with power users at **$500–$2,000**; Naga himself reportedly spent **$1,200 in a single two-hour demo session**. AI-related costs at Uber are up roughly **6x since 2024**. (For scale: Uber's total company-wide R\&D budget was $3.4B in 2025 — that's the context, not the AI tooling line item itself, which Uber hasn't disclosed.)

By **June 2026**, Uber had responded with structure rather than retreat: tiered spending caps starting at a **$1,500/month base per tool**, with a path to request more. COO Andrew Macdonald has since acknowledged the company still can't cleanly draw a line between token spend and the features it actually ships — arguably the more important admission than the dollar figure. Uber is now piloting OpenAI's Codex alongside Claude Code, diversifying rather than retreating from agentic coding entirely.

---

## **🪟 Case study: Microsoft and the quiet Claude Code retreat**

This is the one worth reading carefully, because the popular framing ("Microsoft cut Claude Code over tokenmaxxing") compresses two different stories into one.

**What happened, chronologically:**

* **December 2025** — Microsoft gives Claude Code, Anthropic's coding agent, to thousands of engineers, PMs, and designers in its **Experiences and Devices** division (Windows, Microsoft 365, Outlook, Teams, Surface) — on the company's dime, framed internally as a learning exercise.  
* **Through spring 2026** — Adoption is fast and sticky: **84–95%** of the roughly 5,000-person engineering cohort using it regularly, at reported costs of **$500–$2,000 per engineer per month**. The Verge's Tom Warren, who broke the story via his *Notepad* newsletter, noted Claude Code had become *"perhaps a little too popular"* — engineers were choosing a competitor's tool over Microsoft's own GitHub Copilot.  
* **May 14, 2026** — An internal memo from EVP Rajesh Jha announces Microsoft is cancelling most direct Claude Code licenses across Experiences and Devices, effective **June 30, 2026**. Engineers are redirected to **GitHub Copilot CLI**.

\[\!IMPORTANT\] **Two readings of the same decision, and both are probably partly true:**

1. **The official one:** this is toolchain consolidation. Microsoft wants a coding agent it controls, can integrate with GitHub and its own security/identity stack, and can optimize commercially. Engineers retain some Claude access via Microsoft Foundry and Microsoft 365 Copilot — this isn't a Claude ban.  
2. **The one analysts keep pointing to:** Microsoft is arguably the single organization best positioned to know what enterprise-scale Claude usage really costs, because its own engineers were reportedly among the heaviest users outside Anthropic's own customer base. The pullback lands right at the close of Microsoft's fiscal year, redirects spend to a product Microsoft owns outright, and follows the exact cost curve — flat-fee assumptions meeting usage-based billing at agentic scale — that broke Uber's budget one month earlier.

Microsoft did not officially invoke the word "tokenmaxxing." But the mechanism reported across outlets (Windows Central, The Street, Enterprise DNA, AI Weekly, citing the original Verge scoop) is the same one driving the term everywhere else: a genuinely well-liked tool, adopted faster and harder than any flat-license-era budget model anticipated, hitting a wall the moment its real, metered cost became visible. Whether you call the *cause* tokenmaxxing or just "unbudgeted usage-based pricing," the *effect* is identical.

---

## **📂 Also in the ledger**

A few more data points that didn't make the headline claims but round out the picture:

* **Amazon** reportedly scrapped its internal AI usage-tracking leaderboard after discovering employees were inflating their numbers with pointless queries — including, in one widely repeated anecdote, using frontier models to check the weather. Amazon has since issued internal guidance telling engineers to stop using AI "just to use AI."  
* **Salesforce** built the incentive structure into actual software: a real-time Mac widget tracking each employee's spend against a "minimum expected" target (reportedly $100/month on Claude Code, $70 on Cursor at one point) and a company directory tool to check colleagues' usage. Its annual Anthropic bill has been reported at close to **$300 million**.  
* **Tesla** capped AI spending at **$200 per employee per week**, effective July 6, 2026 — notable given how aggressively the company markets its own AI ambitions.  
* **An unnamed enterprise** reportedly burned through **$500 million in a single month** on Claude, per Axios, simply because no usage limits existed on employee licenses.  
* **Lindy**, a 25-person AI agent startup, went the opposite direction entirely: CEO Flo Crivello moved 100% of the company's inference traffic from Claude to DeepSeek's cheaper open-weight models, cutting costs by roughly 90% — while still expecting to spend more on AI than on payroll.  
* **Palantir CEO Alex Karp** has used the moment to attack per-token pricing itself, publicly asking why AI labs charge by the token at all and branding tokenmaxxing "false progress" aimed at OpenAI and Anthropic's business model — a useful reminder that not every critique of tokenmaxxing is coming from a place of budget discipline; some of it is competitive positioning.

flowchart LR  
    A\["Leadership treats token\<br/\>volume as a KPI"\] \--\> B\["Leaderboards and usage\<br/\>dashboards go up"\]  
    B \--\> C\["Employees maximize\<br/\>visible token spend"\]  
    C \--\> D\["Budget exhausted\<br/\>months early"\]  
    D \--\> E{"How leadership\<br/\>responds"}  
    E \--\>|Restrict| F\["Cancel the tool or\<br/\>hard-cap spend"\]  
    E \--\>|Govern| G\["Model routing,\<br/\>soft limits, FinOps"\]  
    F \--\> H\["Efficiency era"\]  
    G \--\> H\["Efficiency era"\]

---

## **📈 The trend: mania, backlash, budget**

Zoom out and the shape of 2026 is a fairly clean arc: **encourage → leaderboard → panic → cap → normalize.**

But the most important correction to the popular narrative arrived on **July 1, 2026**, when SemiAnalysis published a report ("TokenBudgeting") based on conversations with 50+ enterprises. Its core finding: the Meta- and Uber-scale horror stories, while real, are **not representative**. Citing Ramp data, SemiAnalysis found the top 1% of enterprise AI customers spend nearly **$90,000 per employee annually**; the top 10% spend around **$7,300**; the **median company spends just $136 per employee, per year**. Most Fortune 500 companies, even technically sophisticated ones, still spend under $2,000 per employee annually. The takeaway: tokenmaxxing-scale blowouts stemmed specifically from **poor incentive design at a handful of high-profile companies**, not from AI usage broadly — most of the enterprise AI adoption curve still has a lot of room to grow before cost becomes the binding constraint.

What's actually changing industry-wide:

* **Leaderboards are dead.** Meta and Amazon both killed theirs; nobody's defending the format anymore.  
* **"Cost per outcome" is replacing "tokens consumed"** as the metric that matters — merged PRs, resolved tickets, shipped features per dollar, not raw volume. Salesforce has floated "agentic work units" as one candidate replacement.  
* **Model routing and context engineering are the new differentiators.** Sending routine work to cheaper models and trimming what gets loaded into context on each call is reported to cut costs 60–90% without a quality hit — though critics like UncoverAlpha's Rihard Jarc argue this doesn't shrink total AI bills so much as multiply the volume of (cheaper) tokens used, since the compute is still rented from the same hyperscalers either way.  
* **Vendors are adapting pricing in real time.** Anthropic introduced a separate credit meter for agent tools and third-party harnesses at full API rates in mid-2026; OpenAI shipped enterprise spend analytics and usage caps; GitHub Copilot moved from unlimited access to metered $0.01 credits. Consumption-based and outcome-based pricing together now reportedly exceed per-seat pricing in buyer preference.  
* **Gartner's macro numbers back the mood shift**: worldwide AI spending is projected near $2.5 trillion in 2026 (+69% YoY), yet roughly 25% of planned 2026 AI budgets are expected to slip into 2027, and only about 28% of AI infrastructure projects are seen as fully delivering against their business case.

Pega's CFO Ken Stillwell offered the sharpest pushback on the whole panic: he's called tokenmaxxing framing *"an incredibly self-serving narrative by the AI companies"* themselves — a reminder that the loudest voices declaring a "budget crisis" include vendors with an interest in selling you the routing, caching, and governance tools to fix it.

---

## **🏢 What companies are actually doing**

| Company | Signature move | The details |
| ----- | ----- | ----- |
| **Meta** | Killed the leaderboard | "Claudeonomics" ranked 85K employees; deleted within days of leaking |
| **Uber** | Tiered spending caps | Blew its 2026 budget in 4 months; now caps at $1,500/mo per tool, with an appeal path |
| **Microsoft** | Cancelled Claude Code seats | \~5,000 engineers moved to GitHub Copilot CLI by June 30, 2026 |
| **Tesla** | Hard per-employee cap | $200/week per employee, effective July 6, 2026 |
| **Amazon** | Leaderboard removed \+ guidance | Told staff to curb usage that isn't tied to real output |
| **Salesforce** | Real-time spend dashboards | Mac widget tracking spend vs. soft min/max targets |
| **Walmart** | Per-tool usage ceilings | Introduced limits across its engineering org |
| **Lindy** *(startup)* | Switched vendors entirely | 100% of traffic moved Claude → DeepSeek, \~90% cost cut |

---

## **🧭 My take: how enterprises should actually handle this**

A few honest opinions, having read through this pile of reporting:

1. **Token volume was never going to survive contact with Goodhart's Law.** Any metric that becomes a target stops being a good measure — this is the "lines of code" mistake with a 2026 API bill attached. The moment token count became visible on a dashboard, it stopped meaning what it was supposed to mean.

2. **Huang's framing is a genuine idea wearing a sales pitch.** Tokens-as-compensation is a defensible strategy for a company with Nvidia's margins competing for a tiny, extremely scarce talent pool. It is not a template for a mid-market company to hand to its finance team. If you're building policy off that soundbite, check whether your engineers are actually in the 2–5% earning $500K+ first.

3. **Uber and Microsoft are the same lesson twice.** Both had a tool that genuinely worked, adopted faster than any flat-fee-era budget model anticipated, on pricing that punishes exactly the heaviest (often most productive) users. That's not a story about bad tools or wasteful employees — it's a story about budgeting for a linear-cost world colliding with a nonlinear one.

4. **The panic is bigger than the actual risk — for most companies.** SemiAnalysis's $136-median-spend number is the most important stat in this whole doc. If your org isn't running agentic coding tools across thousands of engineers yet, you are probably not close to an Uber-style blowout. That's not a reason to skip governance — it's a reason to build it *before* you scale, while it's cheap and unglamorous, rather than after, while it's a board-level incident.

5. **The fix looks like FinOps, not prohibition.** Every company in this doc that solved the problem did it with structure, not with a ban:

   * **Real budgets, not blank checks.** Flat "unlimited" seat licenses are exactly what hid the true cost at both Uber and Microsoft until it was too late. Give every team a number.  
   * **Track cost-per-outcome, not cost or volume alone.** Uber's own COO admitted the company couldn't connect spend to shipped features — that gap, not the dollar figure, is the actual failure.  
   * **Kill the leaderboard before someone builds one.** Every company that had one has since deleted it. Skip the step.  
   * **Prefer soft, tiered limits with visibility over hard walls.** The companies handling this best treat caps as guardrails with an escalation path (Uber's model), not a wall that just pushes usage underground.  
   * **Invest in routing and context engineering, but don't expect it to shrink the bill on its own.** It reliably improves cost-per-task. It does not reliably reduce total spend if usage keeps growing to fill the savings — plan for that.  
   * **Tie budgets to project value where you can.** The SemiAnalysis-surveyed airline that pegs token budgets to a project's expected revenue is the most CFO-proof model in this entire doc — it forces an ROI conversation a flat per-seat number never does.

---

## **✅ A practical governance checklist**

* \[ \] Every team/project has an explicit AI token budget — not a flat "unlimited" seat license  
* \[ \] Spend is visible to the people spending it, in near-real time  
* \[ \] No leaderboard ranks individuals by raw token consumption  
* \[ \] Success is measured as cost-per-outcome (merged PRs, resolved tickets, shipped features) — not tokens burned  
* \[ \] Default routing sends routine tasks to cheaper models; frontier models are reserved, not default  
* \[ \] Finance and engineering review AI spend on the same cadence as cloud spend  
* \[ \] Budget owners know their usage-based worst case, not just their average case  
* \[ \] There's a named owner for "AI FinOps" the way there is for cloud FinOps

---

## **📚 Glossary**

\<details\> \<summary\>\<strong\>Context engineering\</strong\>\</summary\> \<br\> The discipline of controlling exactly what gets loaded into a model's context window on each call — trimming stale history, summarizing long threads, and avoiding oversized tool/prompt payloads. Reported to cut token costs 60–90% without hurting output quality when done well. \</details\> \<details\> \<summary\>\<strong\>Model routing\</strong\>\</summary\> \<br\> Automatically sending a task to the cheapest model capable of handling it, and reserving frontier models for work that actually needs them. As of mid-2026, an estimated \~95% of enterprise AI usage still runs on frontier models by default — suggesting most of this savings is still unclaimed. \</details\> \<details\> \<summary\>\<strong\>Agentic coding\</strong\>\</summary\> \<br\> AI usage where the model doesn't just autocomplete a line but autonomously reads a codebase, plans multi-file changes, runs tests, and opens pull requests — the workload pattern behind almost every budget blowout in this doc, since it consumes tokens nonlinearly compared to simple chat-style usage. \</details\> \<details\> \<summary\>\<strong\>FinOps (for AI)\</strong\>\</summary\> \<br\> The emerging discipline of budgeting, forecasting, and governing consumption-based AI spend — modeled directly on the FinOps practices that cloud computing forced into existence a decade earlier. \</details\>

---

## **🔗 Sources & further reading**

**The core claims**

* Tom's Hardware — [Jensen Huang says Nvidia engineers should use AI tokens worth half their salary](https://www.tomshardware.com/tech-industry/artificial-intelligence/jensen-huang-says-nvidia-engineers-should-use-ai-tokens-worth-half-their-annual-salary-every-year-to-be-fully-productive-compares-not-using-ai-to-using-paper-and-pencil-for-designing-chips)  
* CNBC — [Nvidia's Huang pitches AI tokens on top of salary](https://www.cnbc.com/2026/03/20/nvidia-ai-agents-tokens-human-workers-engineer-jobs-unemployment-jensen-huang.html)  
* R\&D World — [Nvidia CEO says engineers should spend at least $250K on tokens annually](https://www.rdworldonline.com/nvidia-ceo-jensen-huang-says-spend-250k-on-ai-tokens-annually-or-hell-go-ape/)  
* The Information — [Uber CTO shows how Claude Code can blow up AI budgets](https://www.theinformation.com/newsletters/applied-ai/uber-cto-shows-claude-code-can-blow-ai-budgets)  
* Forbes — [Uber burns its 2026 AI budget in four months on Claude Code](https://www.forbes.com/sites/janakirammsv/2026/05/17/uber-burns-its-2026-ai-budget-in-four-months-on-claude-code/)  
* The Next Web — [Microsoft's quiet Claude Code retreat](https://thenextweb.com/news/microsoft-claude-code-retreat-ai-cost)  
* TheStreet — [Microsoft CEO sends shocking message to IT employees](https://www.thestreet.com/technology/microsoft-ceo-sends-shocking-message-to-employees)

**The trend & the numbers**

* Wikipedia — [Token maxxing](https://en.wikipedia.org/wiki/Token_maxxing)  
* The Pragmatic Engineer — [Tokenmaxxing as a weird new trend](https://blog.pragmaticengineer.com/the-pulse-tokenmaxxing-as-a-weird-new-trend/)  
* IBM — [Tokenmaxxing is dead, long live valuemaxxing](https://www.ibm.com/think/insights/tokenmaxxing-dead-long-live-valuemaxxing)  
* LeadDev — [Tokenmaxxing and the search for AI metrics that matter](https://leaddev.com/ai/tokenmaxxing-and-the-search-for-ai-metrics-that-matter)  
* SemiAnalysis — [TokenBudgeting: our conversations with enterprises on token spend](https://newsletter.semianalysis.com/p/tokenbudgeting-our-conversations)  
* CNBC — [OpenAI and Anthropic face new AI reality as users shift from "tokenmaxxing" to efficiency](https://www.cnbc.com/2026/06/26/openai-anthropic-new-ai-spending-reality-as-users-shift-to-efficiency.html)  
* Beri.net — [Tokenmaxxing is dead: why Tesla capped AI at $200/week](https://www.beri.net/article/enterprise-ai-spending-caps-tesla-uber-token-hunger-games-cost-governance-2026)  
* Vectrel — [The end of tokenmaxxing: what the enterprise shift to AI efficiency means](https://www.vectrel.ai/blog/end-of-tokenmaxxing-enterprise-ai-efficiency-shift)  
* Exadel — [What is tokenmaxxing and why it's a liability](https://exadel.com/news/tokenmaxxing-ai-productivity-enterprise-roi)  
* A running tracker devoted entirely to this beat: [tokenmaxxing.com](https://tokenmaxxing.com/)

\<div align="center"\>

---

*Compiled from public reporting as of July 2026\. Figures are as disclosed by named sources; where companies haven't published exact numbers, that's noted inline. Not investment or financial advice — just a field guide.*

*Made with research*

\</div\>