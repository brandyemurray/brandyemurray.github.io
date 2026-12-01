---
title: "Bed Flow: A Bed Board You Can Trust, and an AI That Asks First"
kind: build
week: 3
domain: Hospital operations
summary: >-
  A design-first build for a fictional 180-hospital network: an event pipeline that stays correct
  when feeds send duplicates, out-of-order messages and backlogs, a placement agent that ranks only
  safe beds and cites its reasons, and a charge nurse who approves every placement.
image: "/img/posts/bed-flow/bed-board-ui.png"
hide_hero: true
tags: [Architecture, Event-Driven, Google Cloud, AI Agents, MCP, Observability, Healthcare]
facts:
  - 0 of 38,775 beds wrong after 7,297 duplicates and 16,434 late events
  - About 3,200 events per second on 16 workers, against a normal load of 0.5
  - The agent has no tool that can assign a bed; a nurse approves every placement
repo: "https://github.com/brandyemurray/hospital-bed-flow"
pipeline_caption: "The numbers from my latest project's load test and safety checks."
pipeline:
  - stage: Hospitals and beds
    count: "180 / 38,775"
    note: a fictional network, every event synthetic
  - stage: Beds wrong after chaos
    count: "0"
    note: after duplicates, reordering and a 60,000-event replay
  - stage: Events per second
    count: "3,200"
    note: ceiling on 16 workers; 5,350 on 32
  - stage: Placements without a nurse
    count: "0"
    note: enforced by design, not policy
---

When an emergency department admits a patient, someone has to find a bed. Usually that someone is a house supervisor looking at a bed board that's a few minutes behind reality, during the exact hours when the ED is busiest. Patients wait in hallways for beds that already exist.

For week 3 of my build series, I designed and built **Bed Flow** for a fictional network of 180 hospitals. I started where an architect should: with the design, written down, before any code.

Everything here is synthetic: the hospitals, patients and events.

**Links:** [code and design docs on GitHub](https://github.com/brandyemurray/hospital-bed-flow), [architecture (arc42)](https://github.com/brandyemurray/hospital-bed-flow/blob/main/docs/02-architecture.md), [decision records](https://github.com/brandyemurray/hospital-bed-flow/tree/main/docs/adr), [failure modes](https://github.com/brandyemurray/hospital-bed-flow/blob/main/docs/04-failure-modes.md), [Architecture Practice Kit](https://github.com/brandyemurray/hospital-bed-flow/tree/main/practice-kit).

## Design first

Before writing code, I wrote the pieces a team (or an AI coding agent) needs to build the right thing without guessing:

- A **one-page brief** with measurable targets: 99% of admissions on the board within 5 seconds, and zero placements without a nurse's approval.
- **C4 diagrams** in Structurizr DSL, mapped to Google Cloud: Pub/Sub, Cloud Run, Firestore, BigQuery.
- **Nine decision records**, each stated so you could check the code against it. For example: "an event changes a bed only if its sequence number is newer than the bed's version."
- **Event and proposal schemas**, **specs for the agent's tools**, a **failure-modes table** (13 ways it can break, how we'd know, and what it means for patients), and **SLOs with an error budget**.

![Container view](/img/posts/bed-flow/containers.png)

## The hard part is correctness, not speed

Hospital feeds don't deliver messages once, in order. Interfaces retry. A discharge arrives before the transfer that preceded it. After an outage, two hours of messages show up at once.

The fix is two simple rules applied together. Every event has a stable ID, so a repeat is recognized and ignored. Every bed carries a version from the hospital's sequence number, so a late event can't move a bed backwards. Because each event describes a bed's complete new state, the board ends up the same no matter how many duplicates arrive or in what order.

I proved it the way I'd want a team to: with a test that takes a clean event history, scrambles it the way real integrations do, and checks that the board comes out identical. It passed for every hospital and seed I tried. The naive approach (apply messages as they arrive) got beds wrong every time.

## Then I tried to break it

Normal load for the whole network is about half an event per second, so I pushed thousands of times past that.

![Throughput and latency vs load](/img/posts/bed-flow/loadtest-ramp.png)

- The ceiling was about **3,200 events per second** on 16 workers, and **5,350** on 32. Up to 2,000 per second, 99% of updates landed in under 25 milliseconds.
- A **realistic 4-hour EHR downtime** across the whole network (about 7,100 backlogged events) cleared in about 2.5 seconds, every update inside the 5-second objective.
- An **extreme replay** of 60,000 events on top of heavy traffic is where backpressure earns its keep. Latency rose to about 23 seconds at p99, but each worker never held more than 500 messages, nothing was dropped, and when it drained, **0 of 38,775 beds were wrong**.

![Replay: the backlog waits safely while worker memory stays capped](/img/posts/bed-flow/loadtest-replay.png)

That extreme replay would also burn about four months' worth of the error budget in under a minute. That's exactly what an error budget is for: it turns "the board was slow for a while" into a number that tells you to scale out and replay hospital by hospital next time.

## An AI that ranks, explains, and asks first

Placement has two kinds of decisions. Some are non-negotiable: an airborne-isolation patient needs a negative-pressure room; an ICU patient needs an ICU bed. Others are judgment: which of three acceptable beds is best?

So the design draws a hard line:

1. **Eight deterministic rules decide which beds are allowed.** They're plain code with IDs (R01–R08), so everyone can cite them.
2. **The AI ranks only allowed beds and explains why**, citing the rules, the bed's exact version, and the length-of-stay prediction it used. A validator rejects anything uncited, any ineligible bed, and any patient identifier. If the model misbehaves twice, or isn't available, a transparent scorer takes over.
3. **A charge nurse approves.** The agent reaches data through five tools on an MCP server, and none of them can assign a bed. At approval, the system re-checks the bed, so a bed taken in the meantime can't be approved.

![Bed board with cited recommendations awaiting approval](/img/posts/bed-flow/bed-board-ui.png)

## The model that informs ranking

A length-of-stay model (boosted trees in BigQuery ML, registered in Vertex AI) helps choose between beds. Honestly, length of stay is noisy: the model's average error was only about 3% better than a simple baseline. Its value is **catching long stays**, flagging 60% of them versus 23% for the baseline.

Monitoring taught the same lesson as my clinic no-show project. When respiratory season arrived early, input drift was negligible and the overall numbers looked fine, but pulmonary stays were under-predicted by more than a day. Only checking calibration by service line caught it.

![Calibration by service line](/img/posts/bed-flow/los-calibration.png)

## The Director layer: an Architecture Practice Kit

One architect can't sit in every design meeting across 20 projects. So the repo includes what I'd hand every team: a **design-review checklist** (with the items that block build for anything touching patient care), an **ADR template** with a section just for AI components, and a one-page **agent-ready design standard**: contracts before code, decisions where the code lives, invariants as tests, explicit AI seams, least-privilege tools.

Bed Flow's own docs folder is the worked example.

## What I'd do next

- Run the Pub/Sub and Firestore adapters against Google Cloud (they're written to the same contracts and tests, but haven't run against live services yet).
- Add staffing to ranking: a free bed on a unit with no nurse to take the patient isn't really free.
- Pilot at one hospital, measuring time from bed request to approved placement.

## Built with

Python, FastAPI, OpenTelemetry, MCP, scikit-learn, Structurizr; designed for Google Cloud Pub/Sub, Cloud Run, Firestore, BigQuery ML and Vertex AI.
