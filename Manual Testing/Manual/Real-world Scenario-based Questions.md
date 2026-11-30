---
sort: 7
navTitle: Real-world Scenario-based Questions
---

# Real-world Scenario-based Questions

## 1. The release is tomorrow and many tests remain. What do you do?

I stop to assess the critical flows, remaining risk, defect severity, release
impact, and available time. I communicate with stakeholders and prioritise
smoke, core, and high-risk tests. I document the residual risk rather than
claiming full coverage.

## 2. A developer says there is no bug. How do you proceed?

I confirm the steps, environment, requirements, and evidence. I provide a
minimal reproduction and logs. If the issue remains disputed, I discuss the
business impact with QA, development, and product ownership and document the
decision.

## 3. Requirements are unclear. What do you do?

I record assumptions, ask specific questions, and add examples and acceptance
criteria. I involve product, development, and UX stakeholders before
implementation so testing is based on a shared understanding.

## 4. Several tests fail after a build change. How do you respond?

I first compare the build, environment, test data, and recent changes. I
separate product defects from test automation or environment problems, and
report high-impact failures before investigating lower-risk noise.

## 5. You need to test multiple priorities with limited time. How do you choose?

I rank tests by customer impact, revenue risk, legal or security requirements,
frequency of use, recent change, and defect history. I keep stakeholders
informed of what will and will not be covered.

## 6. A production issue is reported. What are your first steps?

I confirm and capture the reproduction details, assess severity and affected
users, notify the incident owner, gather logs, and verify whether a workaround
exists. Then I support diagnosis, verification, and regression checks.

## 7. Test data is missing. How do you continue?

I identify the minimum data required, use safe or masked existing data, create
isolated fixtures, or work with developers to prepare seed data. I ensure
personal or sensitive data is not exposed.

## 8. Automation results are flaky. What do you do?

I stabilise test data and environment dependencies, review waits and
locators, remove shared state, rerun to establish frequency, and examine logs.
I report genuine product failures separately from automation reliability issues.
