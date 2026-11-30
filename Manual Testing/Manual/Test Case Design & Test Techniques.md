---
sort: 4
navTitle: Test Case Design & Test Techniques
---

# Test Case Design & Test Techniques

## 1. What makes a good test case?

A good test case is clear, unambiguous, traceable, repeatable, and focused on
a specific objective. It includes preconditions, test data, steps, and an
expected result.

## 2. What is equivalence partitioning?

Equivalence partitioning divides inputs into groups that should behave similarly.
One representative value is tested from each group.

## 3. What is boundary value analysis?

Boundary value analysis tests values at and immediately beside boundaries,
because defects commonly occur at limits. For a field accepting 18 to 65,
I would test 17, 18, 65, and 66.

## 4. What is decision table testing?

Decision table testing covers combinations of conditions and their resulting
actions. It is useful for rules with many logical combinations.

## 5. What is state transition testing?

State transition testing verifies valid and invalid transitions between states.
For example, an order may change from Created to Paid to Shipped but should not
move directly from Created to Completed.

## 6. What is use case testing?

Use case testing validates complete user journeys, including main, alternate,
and exception flows. It links system behaviour to real user goals.

## 7. What is pairwise testing?

Pairwise testing reduces combinations by ensuring that every pair of parameter
values is tested together at least once.

## 8. What is error guessing?

Error guessing uses tester experience to target areas likely to fail, such as
blank inputs, special characters, large values, time boundaries, and malformed
dates.

## 9. How do you prioritise test cases?

I prioritise by requirement criticality, business impact, usage frequency,
change risk, defect history, and available time.

## 10. How do you handle linked or dependent test cases?

I keep setup explicit in preconditions, isolate test data where possible, and
avoid creating hidden dependencies. Independent cases run reliably and make
failures easier to analyse.
