# Reduce LLM API Costs: Every Lever Ranked by Real Impact, With Prices You Can Check

Most teams trying to cut their LLM bill start by shaving words off a prompt. It's the least effective thing you can do. The levers that actually move an invoice differ by orders of magnitude, and they're not the ones people reach for first. This article ranks them in the order that matters, with real numbers from provider price lists, a worked example, and an honest look at where a routing gateway like Vynaris earns its keep — including its fee, its fine print, and when you're better off calling providers directly.

One note before the numbers: the Vynaris links in this article (marked 👉) are affiliate links. They cost you nothing extra and don't change any price below; every figure is quoted from Vynaris's own pricing page and the providers' published rate cards as of December 2026, so you can verify each one against the official pages before you spend a cent.

## What your bill is actually made of

Every per-token API bills each request with the same formula:

> cost = input tokens × input rate + cached input tokens × cached rate + output tokens × output rate

Take Claude Sonnet 5.5, listed by Anthropic at $2 per million input tokens and $10 per million output tokens. A request with 3,000 input tokens and 800 output tokens costs $0.006 for the input and $0.008 for the output — $0.014 total. The output is only about a fifth of the tokens in that request but more than half the cost. At a million requests a month, that request shape alone is a $14,000 invoice.

Output costs more because generation is a different kind of work. A model reads the whole prompt in one parallel pass, then writes its answer one token at a time, re-reading the weights from memory at every step — NVIDIA's inference optimization writeup calls that step memory-bound. On the median model output runs about twice the input rate; on 117 of the 271 models Tokenando tracks, it's 3× or more.

And production adds multipliers no early estimate covers:

- **Conversation history.** Chat APIs are stateless, so every turn resends the full history. A 20-turn conversation pays for the first message 20 times unless you cache or summarize.
- **Agent loops.** An agent that plans, calls a tool, reads the result, and calls the model again repeats that cycle with a larger context each time. One user task becomes many model calls.
- **Reasoning tokens.** Reasoning models bill their thinking as output tokens. A short visible answer can carry a long, expensive reasoning trace behind it.
- **Retries.** A response that fails JSON parsing or times out after the provider already generated it gets retried — and you pay for both attempts.
- **Cache writes.** Writing to a prompt cache isn't free. On Anthropic, cache writes cost 1.25× base input for a 5-minute cache and 2× for a 1-hour cache. A prefix that gets written and rarely reused raises the bill.

Which term is largest differs by product. That's why the first move isn't a lever at all.

## Step zero: measure per request, per feature

You can't cut what you can't see. Log, for every request, the model, input/cached/output token counts, and the cost — tagged with the feature, endpoint, or customer that generated it. Most APIs return token counts in each response; multiply by published rates if the API doesn't return cost itself.

A week of that data settles arguments. Teams routinely spend a week shrinking a prompt that accounts for 3% of spend while a forgotten nightly job quietly accounts for 40%. Without per-feature attribution you're optimizing blind.

## Lever 1: stop paying frontier rates for work that doesn't need them

This is the biggest lever by a wide margin. Prices between model tiers differ by an order of magnitude or more — the blended-cost spread across tracked models runs from $0.02 to $285 per million tokens. And a lot of common work — classification, extraction, routing, reformatting, short summaries — is frequently indistinguishable between a frontier model and one twenty times cheaper.

Concrete example from Anthropic's current rate card: a 10,000-input / 1,000-output request costs about **$0.06 on Claude Opus 5.5** ($4/$20 per million tokens), **$0.03 on Sonnet**, and roughly **$0.0015 on Haiku 5.5** — 40× less than Opus. If your "hard" traffic is actually 20% of requests, routing the other 80% to Haiku does more than every prompt trick combined.

The reliable method is boring: build an eval set of 50–200 real inputs per feature, define what a correct answer looks like, run it against two or three cheaper models, and keep the cheapest one that passes. Two patterns scale this:

- **Cascade:** send to the cheap model first, escalate to the expensive one only when a validator, confidence score, or schema check fails.
- **Router:** classify the prompt up front and pick the tier before the call.

Vendor benchmarks for routers look promising — Respan reported a 94.1% pass rate on 557 held-out requests against 94.3% for its most accurate single model, at 37% lower cost — but that's Respan testing its own router. The only number that counts is the pass rate on your own traffic. Run your own requests through the cheaper candidate before you commit.

## Lever 2: cut output, not input

Since output tokens bill at 2–3× the input rate, a token saved on the output side is worth two or more saved on input. Practical moves:

- Set a maximum output length on every request. (Note: you're billed on tokens actually generated, not the ceiling — setting `max_tokens` to 4,000 on a call that produces 300 tokens costs the same as setting it to 400. The cap protects you from runaway answers; it doesn't shrink typical ones.)
- Ask for structured, terse formats instead of prose. A clean JSON schema or field list beats five paragraphs.
- Tell the model to be brief, and stop it from restating the question before answering.
- Skip reasoning modes on tasks that don't need them — hidden reasoning tokens bill at the output rate.

One caution: a cap set too tight cuts the answer off mid-response, which costs you the call *and* the result. A clear instruction to be brief beats a hard ceiling for trimming typical answers.

## Lever 3: caching — prompt caching, then response caching

If consecutive requests start with identical text — a long system prompt, tool definitions, reference documents — most providers bill that repeated prefix at a steep discount. OpenAI's documentation says reused tokens are "discounted up to 95%"; Anthropic's cached reads run at roughly a tenth of base input on Sonnet-class pricing.

Two habits make caching work everywhere: keep stable content (system prompt, tools, shared docs) at the start, in the same order, and put what changes — the user's message — last. Then check the fine print, because writing to a cache can cost extra: Anthropic charges 1.25× base input for a 5-minute cache and 2× for a 1-hour one; OpenAI charges 1.25× the standard rate for cache writes on GPT-5.6 and later with a default 30-minute lifetime. A prefix that gets written once and never reused costs *more* than no cache at all — check your break-even.

Response caching goes further and skips the model call entirely: if users often ask the same thing, store the answer for identical requests (deterministic settings like `temperature: 0` or a pinned seed), and always set an expiry so cached answers don't outlive the underlying facts. Semantic caching — reusing answers for *similar* questions — saves more but needs care, because subtly different questions can get the wrong answer.

## Lever 4: batch everything nobody is waiting on

Work that doesn't need an answer while a user waits can run through a batch endpoint at half price on both input and output, with no quality difference — it's the closest thing to a free saving in this whole list.

- **OpenAI Batch API:** 50% discount, results within a 24-hour window, separate rate-limit pool.
- **Anthropic Message Batches:** 50% of standard prices, most batches finish within an hour.

Good candidates: offline evals, backfills, data enrichment, nightly summaries, embedding refreshes. The trade is latency and some plumbing — you submit, poll, download, and reconcile results by ID. DeepSeek also prices by time of day in some cases: its pricing page lists off-peak rates at half of peak rates (peak hours 01:00–04:00 and 06:00–10:00 UTC, Monday–Friday), so schedulable work can move to the cheap hours.

## Lever 5: send less input — worth doing, just fourth

This is the lever everyone reaches for first and it ranks fourth for a reason: input is the cheaper side of the bill. That said, it works, and it often *improves* accuracy, because models can lose track of details buried in very long context. It's one of the rare optimizations that helps on both axes.

- Retrieve the few passages that matter instead of stuffing whole documents in. Selective retrieval is usually cheaper *and* more accurate than sending everything.
- Strip boilerplate, navigation text, signatures, and duplicated content from inserted material.
- Prefer compact formats — a field list beats a verbose HTML table.
- Tighten the system prompt: remove repeated or contradictory instructions, keep only examples that earn their tokens.
- For chat, summarize old turns instead of resending them verbatim, and store facts (customer name, order number) as structured state rather than a full transcript.

## Lever 6: fix the operational leaks

- **Retries.** Every failed attempt bills normally. Structured outputs — where the provider constrains generation to your JSON schema — remove most parse failures at the source. Use an idempotency key so a replayed response doesn't charge twice.
- **Agent step limits.** Cap the number of model calls per task. An agent stuck in a tool-calling loop can burn a day's budget on one user request.
- **Avoid unnecessary calls.** Use plain code for deterministic work — date formatting, calculations, validation, keyword filters. Combine steps when quality allows: one call that classifies *and* extracts can replace two.
- **Separate dev and prod keys.** Your test suite bills normally, and splitting the keys is the first step to seeing (and shrinking) it.
- **Watch for repricing.** Rates move in both directions, and expiring introductory pricing is a common surprise. Check the price list whenever you plan a change — never price from memory.

## Lever 7: spend controls, before you need them

Optimization lowers the price per request; controls keep the total where you planned it:

- Separate API key per service, each with monthly and daily spend caps.
- Tokens-per-minute limits so a runaway loop fails with 429s instead of spending.
- Per-user or per-tenant quotas in your application.
- A prepaid balance with low-balance alerts — the final ceiling on what a bug can burn overnight.

## Where a router or gateway fits

Once you've done the work above, there's one more layer: buying the same model weights for less, or letting a routing layer pick the cheapest model that passes your quality bar automatically. Gateways differ in how they charge for this, and the honest answer is that the fee only pays for itself if the routing savings exceed it. Some, like Respan, bundle cost data with evals so a cheaper route and its quality score show up side by side. Smouter benchmarks its provider pool and reports savings per response. Compare them on the same terms: what fee they add on top of the model price, what evidence they publish that the routing actually fires, and whether you get a per-request receipt you can audit.

That's the frame for evaluating Vynaris, which I'll walk through specifically — including the parts its own review pages flag.

## Vynaris, specifically: what it is, what it costs, and the catch

Vynaris (vynaris.com) is an OpenAI-compatible inference gateway with a routing layer. Integration is a base URL change — point any OpenAI SDK client at `https://api.vynaris.com/v1`, or an Anthropic SDK client via a base URL override — and every request can be routed. You can send `model: "auto"` and let the router decide, or request a frontier model by name and get it transparently right-sized, with the substitution disclosed in the response. Each response carries a cost receipt — request ID, the model you requested, the model that actually served it, what it cost, and what the same tokens would have cost at the requested model's list price — plus `x-vynaris-*` headers.

The billing structure is simple: **routed requests bill at the provider's list price plus a fee — 3% on your first $500 of monthly usage, then 1% for the rest of that month.** Everything is prepaid credit with no overages: requests stop when your balance hits zero, and per-key spend caps are built in. Top-ups run $20/$50/$100/$250/$500, credit never expires, and unused credit is refundable on request minus processor fees. There's no free signup credit — a human-funded top-up of at least $20 has to land before the first billable request.

Here are all the plans currently on the pricing page:

| Plan | Price | Billing | What you get | Buy |
| --- | --- | --- | --- | --- |
| Pay-as-you-go | Top-ups from $20 | One-time prepaid credit, never expires | Routed models at provider list price + 3%/1% fee; per-key caps; no overages | [ prepaid API credit](https://vynaris.com/?via=i7m8f9h4) |
| S | $20/month | Monthly, adds $20 API credit on renewal | Same routed billing; unused credit rolls over | [ $20 plan](https://vynaris.com/?via=i7m8f9h4) |
| L | $50/month | Monthly, adds $50 API credit on renewal | Routed billing **plus access to Vynaris-hosted uncensored models** | [ $50 plan](https://vynaris.com/?via=i7m8f9h4) |
| XL | $150/month | Monthly, adds $150 API credit on renewal | Routed billing plus hosted uncensored models | [ $150 plan](https://vynaris.com/?via=i7m8f9h4) |
| Enterprise | $5,000/year | Annual | Gateway installed on your own infrastructure, routing through your own provider accounts at your rates | [ enterprise install](https://vynaris.com/?via=i7m8f9h4) |

Payment runs through Dodo Payments as merchant of record: card, local methods, or stablecoins. The $50 and $150 plans can also be paid in Monero (XMR) at +20%, paid directly to Vynaris's wallet and credited after two network confirmations — relevant if you want payment privacy.

The hosted models are a separate lane with published per-token rates (128K context, OpenAI-compatible, no prompt or output retention): Qwen3.6-35B-A3B at $1/$5 per million input/output tokens, Qwen3.8-27B at $1/$7, DeepSeek-V4-Flash at $2/$11, and GLM-5.3 at $5/$20. These are reduced-refusal models aimed at specialized workloads, included with the $50 and $150 plans only — not with top-ups or the $20 plan.

Now the catch, stated plainly, because it's the difference between a good buy and a refund:

- **The fee is real.** 3% on the first $500 a month (1% after) comes on top of the model price. If routing rarely picks a cheaper model for your traffic, you pay slightly more than calling OpenAI or Anthropic directly. The counterweight is the per-request receipt — `cost_usd` vs `direct_equivalent_usd` on every response — so you can measure, on your own traffic within a month, whether the routing savings exceed the fee. That's a better test than any marketing number.
- **It's an early product.** The savings figures on the homepage are the vendor's own, and published routing studies show reductions on specific evaluated datasets, not a guarantee on yours. If you need an established vendor with a long track record and compliance paperwork, skip it or use the self-hosted enterprise option where the gateway runs on your own infrastructure and Vynaris never appears in your compute bill.
- **Your traffic passes through a third party.** If that's a compliance problem for you, it's a dealbreaker regardless of price.
- **No free credit.** You fund at least $20 before the first billable request, so your test costs twenty dollars. Given that one Haiku-vs-Opus routing decision on a moderately busy feature can save multiples of that per month, it's a reasonable experiment — but it is a real cost, not a trial.

Who it fits: developers running agents or apps on OpenAI- or Anthropic-compatible APIs who want requests right-sized where eval evidence allows it, a receipt on every call, prepaid hard spend caps, and no seat charges. Who should walk away: anyone who always needs one specific frontier model, can't route traffic through a third party, or wants a vendor with years of history. If you want to look at the current rate card and plans yourself, start here: [👉 Vynaris pricing and plans](https://vynaris.com/?via=i7m8f9h4).

## A worked example, so you can see the levers stack

Assume a support assistant: 3,000 input tokens and 400 output tokens per request, 20,000 requests a month, on a mid-size model priced at $1/$4 per million tokens (illustrative rates — substitute your own).

- **Baseline:** (3,000 × $1 + 400 × $4) ÷ 1,000,000 = $0.0046 per request ≈ **$92/month**.

Apply three tactics without touching the model:

1. Trim retrieved context from 1,800 to 900 tokens → input falls to 2,100.
2. Cache the 800-token system prompt at a cached rate of $0.25 per million → those tokens cost a quarter of full price.
3. Tighten the output instruction → output falls to 250 tokens.

- **New input cost:** (1,300 × $1 + 800 × $0.25) ÷ 1,000,000 = $0.0015
- **New output cost:** 250 × $4 ÷ 1,000,000 = $0.001
- **New total:** $0.0025 per request ≈ **$50/month** — nearly half, before any routing.

Routing the simple half of that traffic to a cheaper model would cut it further. This is also the fastest sanity check on a gateway: run your before-and-after receipts side by side for a month and let the numbers, not the homepage, decide.

## What not to do

- **Don't cut quality to save pennies.** If a cheaper setup produces more errors, human correction time can cost far more than the tokens saved. Compare total cost including review.
- **Don't optimize without a test set.** Every change — a new model, a trimmed prompt, a tighter cap — should be checked against the same 50–200 real cases before you ship it.
- **Don't strip safety instructions.** Rules about data handling and accuracy belong in the prompt even if they cost tokens.
- **Don't set output caps blindly.** A cap that truncates answers mid-sentence wastes the entire call. Instructions first, caps as a backstop.
- **Don't cache a prefix nobody reuses.** Cache writes cost extra; a single-use prefix is a penalty, not a saving.

## The order I'd actually do this in

1. Instrument and tag for a week. Rank features by spend.
2. Put spend caps and per-service keys in place immediately — it costs nothing and stops the worst day of your life from being a bug's day.
3. For your top two or three features, build an eval set and test cheaper models. Keep the cheapest that passes.
4. Trim prompts and reorder them for prefix caching; set deterministic parameters where answers should repeat.
5. Move anything non-interactive to batch — 50% off with no quality trade-off.
6. Fix retries with structured outputs and idempotency keys; cap agent steps.
7. Then — and only then — evaluate gateways and routers on your own traffic, receipts in hand.

## FAQ

**What's the single fastest way to reduce LLM API costs?**
Move work that doesn't need a frontier model to a cheaper one. Model choice dwarfs every prompt optimization combined because tier prices differ by an order of magnitude or more. Test on your real traffic to find where quality actually degrades.

**Do cheaper models reduce quality?**
For classification, extraction, routing, reformatting, and short summaries, frequently not measurably. They show weakness on hard reasoning and coding. The only reliable answer comes from running your own inputs through both with a clear pass criterion.

**Does shortening prompts save much?**
Less than people expect. Input is the cheaper side of the bill, so trimming is the fourth-best lever after model choice, output reduction, and caching. Still worth doing — it often improves accuracy too — but it won't rescue a budget on its own.

**Does prompt caching always reduce cost?**
Only when requests share an identical beginning and the cache is actually reused. Some providers charge extra to write the cache (1.25× at Anthropic and on recent OpenAI models), so a prefix used once can cost more than no cache. Keep stable content first, variable content last, and check each provider's write cost and cache lifetime.

**How do I prevent a surprise LLM bill?**
Separate API key per service, monthly and daily spend caps on each, tokens-per-minute limits so loops fail with 429s instead of spending, and a prepaid balance with low-balance alerts. A prepaid gateway like Vynaris hard-caps this by design — requests stop at zero balance.

**Is Vynaris worth the 3% fee?**
Only if its routing saves more than the fee on your traffic — and it's built so you can check exactly that. Every response reports what you paid versus what the requested model's list price would have charged. Run a month on your real mix, read the receipts, and if the gap doesn't clear 3%/1% plus the convenience, the honest move is to go back to calling providers directly. The fee is small; the routing savings, where they fire on high-volume right-sizable work, are not.
