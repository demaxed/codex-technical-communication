# Technical communication

A Codex skill for explaining engineering decisions, debugging incidents, and reporting implementation results. It leads with the conclusion, separates evidence from hypotheses, and keeps the constraints that could change the decision.

## Install

To install for your user account, clone the repository into an unused skill directory.

```sh
git clone https://github.com/demaxed/codex-technical-communication.git ~/.agents/skills/technical-communication
```

## Try it

```text
$technical-communication
Our p99 budget is 100 ms. On the same replay, a 5-minute TTL gave us
91% cache hits and 78 ms p99. A 30-minute TTL gave us 95% and 124 ms.
We haven't tested peak traffic. Which policy should we ship?
```

> Keep the 5-minute TTL. It met the latency budget on the replay. The longer TTL improved the hit rate by 4 percentage points but exceeded the budget by 24 ms. Verify the shorter TTL under peak load before rollout.

The skill defaults to a compact answer. Ask for an ultra-compact verdict or a detailed explanation when needed.

[Skill instructions](SKILL.md) · [Worked examples](references/examples.md)
