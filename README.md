# Pare

**Pay for what's new.**

Pare is a planned advisor agent for developers and small teams who run chatbots or agents on paid LLM APIs. The idea is that it tests token-saving strategies on your own conversations, measures cost, speed and answer quality, recommends one with evidence, and gives you code you can drop into your app.

## Status: planning. Nothing is built yet.

There is no working version and there are no results. This repo exists so the project is built in public. The code will be added as it is written.

## The problem

LLM APIs don't remember anything between calls, so every reply resends the whole conversation. A worked example, not a measurement: assume 500 new tokens per turn, input tokens only, no caching. Turn *n* then sends 500n input tokens, so over a 20-turn chat you send 500 × (1 + 2 + … + 20) = 105,000 input tokens against 10,000 that were new. That is about 10.5x the input tokens you typed.

Real bills depend on caching, uneven turn lengths and more. Trimming old messages looks like the obvious fix, but it can cut something the model needs later, and it can interact badly with prompt caching. Part of the point of Pare is to test that on real conversations instead of guessing.

## Planned approach

- Take an LLM conversation as input.
- Try several token-saving strategies on it (for example trimming, summarising, caching-aware changes).
- Score each strategy on cost, latency and answer quality.
- Recommend one and generate drop-in code for it, with a report showing why.
- Compare the recommendation against a baseline: the same model using a popular context-optimisation skill.

A later mode may import a Claude Code session log and advise on habits and setup, run locally. API mode comes first.

## Feedback

I'm looking for people who pay for LLM API usage. If you have a long-running conversation that got slower or pricier than you expected, I'd like to hear what happened. Open an issue or join the waitlist: https://claude.ai/artifact/Pksp3H7Ea6rXAABonfCAFw

## Licence

MIT. See [LICENSE](LICENSE).
