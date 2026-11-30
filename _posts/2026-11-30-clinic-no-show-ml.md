---
title: "Clinic No-Shows: The Alarm That Mattered Wasn't the Loud One"
kind: build
week: 2
domain: Outpatient clinics
summary: >-
  An end-to-end ML lifecycle on Snowflake: a no-show model that beats a simple rule,
  a fairness check, the Model Registry, batch scoring, monitoring, and a retrain.
  After a real-world shift, every overall number looked fine while telehealth
  patients were quietly under-served. Only checking by segment caught it.
image: "/img/posts/clinic-no-show/overall-vs-telehealth.png"
hide_hero: true
tags: [Snowflake, Machine Learning, Model Registry, XGBoost, Monitoring, Healthcare]
facts:
  - 16% more no-shows reached with the same daily call capacity
  - Payer left out of the model, and fairness checked anyway
  - Segment monitoring caught a 10-point telehealth gap the overall numbers hid
repo: "https://github.com/brandyemurray/clinic-no-show-ml"
pipeline_caption: "The numbers from my latest project, run end to end in Snowflake."
pipeline:
  - stage: Appointments scored
    count: "201,697"
    note: across 12 fictional clinics, January 2025 to October 2026
  - stage: More no-shows reached
    count: "16%"
    note: than a simple rule, with the same 6 calls per clinic per day
  - stage: Telehealth gap found
    count: "10 pts"
    note: under-predicted while the overall numbers looked fine
  - stage: Model versions
    count: "2"
    note: V2 promoted on a rule written down before the comparison
---

Every clinic loses appointments to no-shows, and every front desk has a limit on how many reminder calls it can make. So the real question isn't "who will no-show?" It's **"who should we call first?"**

For the second project in my weekly build series, I built a model to answer that for a fictional 12-clinic network, then followed it past the demo: into the Model Registry, through months of daily scoring, through a change in the real world, and into a retrain. The interesting part happened after deployment.

Everything here is synthetic: no real patients, clinics or outcomes.

**Links:** [code on GitHub](https://github.com/brandyemurray/clinic-no-show-ml), [the notebook](https://github.com/brandyemurray/clinic-no-show-ml/blob/main/snowflake/03_ml_lifecycle_notebook.ipynb), [monitoring SQL](https://github.com/brandyemurray/clinic-no-show-ml/blob/main/snowflake/04_monitoring.sql), [model card](https://github.com/brandyemurray/clinic-no-show-ml/blob/main/docs/model_card.md).

## Measure what the clinic actually does

Each clinic can make about six reminder calls a day. So instead of judging the model only on AUC, I measured it the way the front desk would use it: if each clinic calls its six riskiest appointments every day, how many of those calls reach someone who would have missed?

And before trusting a model, it has to beat what a clinic would do without one. The baseline rule: call people who've missed before, then those who booked furthest out.

| On the Q1 2026 holdout | AUC | Calls that reach a likely no-show | Share of all no-shows reached |
|---|---|---|---|
| Baseline rule | 0.725 | 42.8% | 38.5% |
| **XGBoost model** | **0.769** | **49.6%** | **44.6%** |

Same staff time, about **16% more no-shows reached**.

![Holdout metrics in the Snowflake notebook: AUC 0.769 vs 0.725 for the rule](/img/posts/clinic-no-show/baseline-vs-model.png)

## Leave payer out, then check fairness anyway

Insurance type (commercial, Medicaid, Medicare, self-pay) is deliberately **not** a model input. I don't want a model that learns "Medicaid patients get flagged." But leaving a column out doesn't guarantee fair outcomes, so I checked. The model ranks every payer group about equally well (AUC 0.74 to 0.78). It slightly under-predicts for Medicaid and self-pay patients, which went into the model card as something to watch.

![Fairness check by payer group](/img/posts/clinic-no-show/fairness-by-payer.png)

## Register it, then let it run

The model went into the **Snowflake Model Registry** as V1, with its metrics, its training window and a note that payer was excluded. That matters in healthcare: you can always answer "which model made this prediction, and how good was it when we approved it?" From there, the registered model scored every appointment from April through October 2026, the way it would run nightly.

## Then the world changed

On July 1, the network switched reminder vendors and a provider shortage pushed appointments further out. No-shows jumped from about 19% to about 28%.

Here's the trap. **The model kept up.** Booking lead time is one of its inputs, so when waits got longer, its predictions rose right along with reality. Month by month, predicted and actual stayed within about a point. If I had only watched the overall numbers, I would have said the model was fine.

![Overall, predicted and actual no-show rates stay together after July. For telehealth, the model under-predicts by about 10 points.](/img/posts/clinic-no-show/overall-vs-telehealth.png)

My monitoring checks three things, and every month from July on, all three fired:

- **Input drift** on lead time (PSI about 0.37, where 0.25 counts as major). Loud, but the model was already handling it. Drift alone isn't a reason to retrain.
- **AUC drop**, from 0.77 to about 0.74. Real, but gradual.
- **Segment miscalibration: telehealth.** The model predicted about 24% no-shows for telehealth visits when the real rate was 31 to 35%. Roughly 2,000 telehealth patients a month were sliding down the call list and not getting the reminder they needed.

That last one is the one that mattered, and it's the one that overall numbers and drift alarms would never have shown. In healthcare, that's exactly how a model fails one group of patients while every dashboard stays green.

![The ALERTS view in Snowflake: input drift, AUC drop and telehealth miscalibration every month from July](/img/posts/clinic-no-show/alerts.png)

One more trap worth naming: the model's call precision *rose* after July, from about 49% to 62%. That looks like improvement, but it isn't. When far more people no-show, almost anyone you call is more likely to be one. I don't trust a metric until I know what moves it.

## Retrain, and decide before you compare

I retrained V2 on data through August and wrote the promotion rule down **before** looking at the results: promote only if AUC improves **and** the telehealth gap shrinks. Otherwise it's too easy to talk yourself into whichever model you like.

| September–October 2026 | AUC | Call precision | Telehealth gap |
|---|---|---|---|
| V1 (champion) | 0.739 | 60.4% | −8.1 pts |
| V2 (challenger) | **0.752** | **62.0%** | **−6.3 pts** |

V2 won on both counts and became the default version. V1 stays in the registry, so rolling back is one line.

But the honest result is that **retraining narrowed the telehealth gap without closing it.** Something changed for telehealth patients that no input explains: maybe the new reminder vendor handles virtual visits badly, maybe it's a technology barrier. The next step isn't another retrain. It's asking the clinics what changed, then adding what we learn as a feature.

## What I'd do in production

- **A scheduled Snowflake alert** on the monitoring view that emails the model owner each month, instead of someone remembering to look.
- **Segment checks for every group that matters clinically**, including visit type, payer, age band and clinic, each with a minimum sample size so small groups don't cause false alarms.
- **Humans stay in the loop.** The model only orders the call list. Staff decide who to call and what to say.
- **A standing retrain rule**, monthly until the telehealth gap is under 3 points, with promotion criteria agreed with clinic leadership in advance.

## Lessons from running it for real

I tested everything locally first, and Snowflake still had opinions. `ROWS` is a reserved word. Snowpark hands small number columns to pandas as 8-bit integers, so `prior_no_shows * 1000` overflowed. The newer Workspace notebooks start without a current database, so the Model Registry couldn't find one. All three fixes are in the repo.

## Built with

Snowflake (Model Registry, Snowpark, Notebooks, SQL views), Python, XGBoost, scikit-learn and pandas.
