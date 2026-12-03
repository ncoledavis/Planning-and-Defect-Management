# Lab: Test Planning and Defect Management

## Topics

- Test planning
- Test case design
- Test execution
- Defect reporting
- Confirmation testing

## Learning Objectives

- Create a test plan for a small application.
- Define test objectives, scope, risks, and entry and exit criteria.
- Design and execute test cases.
- Compare expected and actual results.
- Write a reproducible defect report.

# Deliverables

## Step 1: Create a Test Plan

Create a brief test plan for the provided Counter application.

Include:

- Test objectives
- What is in and out of scope
- The testing approach
- The test environment and tools
- At least one product risk
- Entry and exit criteria

## Step 2: Design Test Cases

Create at least four test cases for the application.

For each test case, include:

- Test case ID
- Starting state
- Actions
- Expected result

At least one test case should involve multiple actions in sequence.

## Step 3: Execute the Tests

Run your test cases against the application.

For each test case, record:

- Actual result
- Pass or fail

Repeat any failed test to determine whether the result can be reproduced.

## Step 4: Report a Defect

If you find a defect, create one defect report.

Include:

- Defect ID and title
- Related test case
- Test environment
- Steps to reproduce
- Expected result
- Actual result
- Severity and priority
- Status

If none of your tests fail, state that you did not find a defect and identify the tests you performed.

## What to Submit

1. Create and initialize a GitHub repository.
2. Commit and push your work to the repository.
3. Make sure the repository is public. Private repositories will not receive credit.
4. Submit the URL on canvas

## AI Transparency

AI was used to clean up this file.

---

# My Lab Work
- [Test Plan](docs/01-test-plan.md)
- [Test Cases and Results](docs/02-test-cases-and-results.md)
- [Defect Report](docs/03-defect-report.md)

**Summary:** I ran 5 test cases. 3 passed and 2 failed. Both failures come from one bug (DEF-001): the Decrement button adds 1 instead of subtracting 1.

## AI Transparency
AI (Kiro) helped me write these documents and run the tests.
