# Defect Report

| Field | Details |
|---|---|
| **Defect ID** | DEF-001 |
| **Title** | Decrement button increases the count instead of decreasing it |
| **Related test case** | TC-04 (also TC-05) |
| **Test environment** | macOS (Apple Silicon), Node v24.21.0, counter-app `src/App.tsx` (React 19) run in a jsdom test script |
| **Severity** | High. One of the three main features is broken and shows the wrong number. |
| **Priority** | High. It is a quick fix and users will see it right away. |
| **Status** | Open |
| **Reproducible?** | Yes. Happened 2 out of 2 times for TC-04 and 2 out of 2 times for TC-05. |

## Steps to Reproduce
1. Open the Counter app. The page shows "Count: 0".
2. Click **Increment** 3 times. The page shows "Count: 3".
3. Click **Decrement** once.

## Expected Result
The page shows "Count: 2".

## Actual Result
The page shows "Count: 4".

## Extra Info
Clicking Decrement when the count is 0 shows "Count: 1" instead of going down.

Likely cause: in `src/App.tsx`, the Decrement button runs `setCount(count + 1)`. It should be `setCount(count - 1)`. I did not change the code because my job is testing, not fixing.
