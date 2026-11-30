---
sort: 5
navTitle: Bug & Defect Management
---

# Bug & Defect Management

## 1. What is a bug life cycle?

A common life cycle is New, Assigned, Open, Fixed, Ready for Retest, Reopened,
Closed, or Rejected/Duplicate. The exact statuses depend on the organisation.

## 2. What should a good bug report contain?

A good report contains a clear title, environment, steps to reproduce, actual
result, expected result, severity, priority, evidence, and relevant logs or
data. It should be factual and not contain blame.

## 3. What is the difference between severity and priority?

Severity measures the impact of a defect on the system. Priority indicates how
soon it should be fixed. Both should be considered to decide release actions.

## 4. How would you reproduce an intermittent defect?

I record exact steps, environment, data, timing, logs, and frequency. I review
correlations such as sessions, network, concurrency, caching, or service
responses, then try controlled variations to isolate the cause.

## 5. What do you do when a developer rejects a bug?

I review the report, reproduce again, compare it with requirements and user
behaviour, and attach evidence. If it remains disputed, I discuss it calmly
with the developer and product owner and document the agreed decision.

## 6. What is a defect triage?

Defect triage is a meeting where QA, development, and product stakeholders
review defects, confirm validity, agree severity and priority, assign owners,
and decide release and retest plans.

## 7. What is defect leakage?

Defect leakage is a defect that escaped testing and was found after release or
during a later test stage.

## 8. What is defect escape?

Defect escape is a related term describing a defect found by users or after
deployment. It helps evaluate testing effectiveness and improve coverage.

## 9. How do you classify duplicate and similar defects?

I use the application area, exact symptoms, steps, environment, root cause,
and existing defect history. Exact symptoms may differ but share the same
underlying cause.
