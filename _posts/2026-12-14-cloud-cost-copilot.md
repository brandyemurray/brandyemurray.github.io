---
title: "Cloud Cost & Capacity: Commit After You Clean Up"
kind: build
week: 4
domain: FinOps & capacity planning
summary: >-
  A FinOps toolkit on the FinOps Foundation's FOCUS billing format: chargeback, waste rules graded
  against planted waste, a forecast that gives AI spend its own line, Savings Plans sized to the
  low case, and an agent that proposes savings a person approves.
image: "/img/posts/cloud-cost-copilot/commitment.png"
hide_hero: true
tags: [FinOps, Cloud Cost, Capacity Planning, Forecasting, AI Agents, MCP, Snowflake]
facts:
  - $37.5K a month in waste found, about 18% of the bill
  - Giving AI spend its own forecast line cut the monthly miss from 11.2% to 5.9%
  - A Savings Plan sized after cleanup saves $349K a year and stays fully used in the low case
repo: "https://github.com/brandyemurray/cloud-cost-copilot"
pipeline_caption: "The numbers from my latest project's analysis of a fictional company's cloud bill."
pipeline:
  - stage: Monthly cloud bill
    count: "$202K"
    note: November 2026, FOCUS format
  - stage: Waste found
    count: "$37.5K/mo"
    note: 322 findings across six rules
  - stage: Savings Plan savings
    count: "$349K/yr"
    note: fully used even if demand drops
  - stage: Changes made without a person
    count: "0"
    note: the agent proposes; owners decide
---

A cloud bill tells you what happened. FinOps is about what to do next: who owns each dollar, what's waste, what to commit to, and how to get engineers and finance to act on it.

For week 4 of my build series, I built a FinOps toolkit on the **FOCUS** billing format from the FinOps Foundation. The instance types, prices, regions, tag structure and the share of untagged resources (31.3%) come from the Foundation's [anonymized real billing sample](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data) (CC BY 4.0). The company is fictional: **Summit Peak Resorts**, the ski-resort company from my observability lab, now with a cloud bill, a winter peak and a new AI personalization program. Its waste is planted, so every rule can be graded.

**Links:** [code on GitHub](https://github.com/brandyemurray/cloud-cost-copilot), [Snowflake scripts](https://github.com/brandyemurray/cloud-cost-copilot/tree/main/snowflake), [agent and validator](https://github.com/brandyemurray/cloud-cost-copilot/tree/main/agent).

## Inform: who owns every dollar

Tags explained 86.5% of November's $202K. For the rest, I fell back to the account owner, which sounds safe but was right only 91.5% of the time, because 15% of teams deploy into another unit's account. Shared networking and unused commitments are split by each unit's direct spend.

The account map is a patch, not a plan. Tag coverage is the first FinOps metric I'd report.

## Optimize: waste, with evidence

Six rules, each with the evidence behind every finding:

![Monthly savings found, by rule](/img/posts/cloud-cost-copilot/waste.png)

| Rule | $/month | Precision | Recall |
|---|---|---|---|
| Non-prod running 24x7 | $27,118 | 88% | 74% |
| Idle instances (3 are GPU notebooks left on: $3.3K) | $4,484 | 100% | 100% |
| Oversized instances | $3,551 | 100% | 96% |
| Old snapshots, no retention tag | $2,012 | 100% | 100% |
| Unattached volumes | $1,218 | 100% | 100% |
| Previous-generation types | $44 | 100% | 82% |

The biggest rule is also the least certain, and that's the interesting part. Its false positives are dev GPU machines that run training jobs overnight, so "turn it off at night" is wrong for them. Most of its misses (23 of 28) are machines with no tags: nobody can tell they're non-prod. A rule can find the money. Only the owner knows whether the machine is needed.

## A forecast that knows AI is different

![Cloud spend forecast with a separate AI line](/img/posts/cloud-cost-copilot/forecast.png)

GPU spend went from $10K in May to $42.7K in November 2026, and it doesn't follow ski season. One seasonal model on the whole bill missed by 11.2% a month after the ramp, worse than repeating last month (8.6%). Forecasting AI as its own line, next to a seasonal model for everything else, cut the miss to 5.9%.

Next 12 months: **$2.73M expected, $2.42M to $3.27M** (P10 to P90). It's the same idea as the AI spend line in the Montana biennium forecast I built: new demand with no history gets its own driver and its own uncertainty.

## Optimize: how much to commit

A Savings Plan is a promise to spend a set amount per hour for a year in exchange for a discount (28% assumed here). I wrote the rule before looking at results: **commit no more than the lowest day of the low-demand forecast, after planned cleanup.**

![Annual savings by commitment level](/img/posts/cloud-cost-copilot/commitment.png)

| Option | $/hour | Low demand | Expected | High demand |
|---|---|---|---|---|
| Recommended: sized after cleanup | $102.56 | $349K saved, 100% used | $349K | $349K |
| Sized on today's bill, before cleanup | $137.52 | $138K saved, **$238K unused** | $455K | $468K |

Committing before cleanup looks better on the expected line. But cleanup removes about $50 an hour of on-demand compute, so that commitment is sized for machines you're about to turn off. **Clean up first, then commit.** And show leaders the low line, not just the expected one.

## Logs: what needs Splunk, and what just needs storage

At the State of Montana, I planned moving log storage from Splunk to Snowflake, because most logs only need to be kept and occasionally searched. Here, keeping 25% of the volume in Splunk for real-time security alerts and storing the rest in Snowflake nets $14K to $49K a year, depending on the Splunk price. The prices are labeled assumptions; the decision structure is the point.

## Operate: an agent that proposes, and a person who decides

An MCP server gives an AI agent five tools: four that read and one that files a proposal. There's no tool to approve, stop, delete or buy. Every proposal passes a validator: it cites real findings, claims no more than the evidence supports, recommends rather than orders ("terminate now" is rejected), and keeps account numbers out of the text. Then a named person approves it in a review queue.

## What's honest about it

- The company is synthetic; the prices and tag patterns are real.
- The discount, the Splunk price and the Snowflake prices are labeled assumptions.
- The Snowflake SQL mirrors the Python rules but hasn't been run end to end yet. That's next.
- 18 tests cover cost reconciliation, rule precision, the commitment math, the validator, and the fact that the agent has no approve tool.

## Built with

Python, pandas, MCP, SQLite, matplotlib; Snowflake SQL and Snowflake ML FORECAST; the FinOps Foundation's FOCUS 1.0 specification and sample data.
