# Test Plan: Counter App

## Test Objectives
- Check that the Counter app shows the right number.
- Check that the Increment, Decrement, and Reset buttons each do what their names say.
- Find bugs and write them down so a developer can fix them.

## Scope
**In scope**
- The count text ("Count: N") on the page
- The Increment button
- The Decrement button
- The Reset button
- Using the buttons one after another

**Out of scope**
- How the page looks (colors, fonts, layout)
- Different browsers and phones
- Speed and load testing
- Security testing
- Code inside React and Vite themselves

## Testing Approach
- I am doing **manual-style functional testing** (black box). I look at what the app does, not how it is written.
- I write each test case first, then run it, then compare the expected result to the actual result.
- If a test fails, I run it again to see if the bug happens every time.
- Because `npm install` did not work on my Mac (see Environment), I ran the real `App.tsx` file in a small throwaway test script. The script renders the app, clicks the buttons, and reads the "Count" text. This script is not part of the repo.

## Test Environment and Tools
| Item | Value |
|---|---|
| Computer | MacBook (macOS, Apple Silicon arm64) |
| Node.js | v24.21.0 |
| App | counter-app (React 19 + TypeScript + Vite), file `src/App.tsx` |
| Tools | esbuild (to bundle the app), jsdom (a fake browser), React `act()` (to click buttons) |
| Git/GitHub | To save and share my work |

**Problem I ran into:** `npm install` in `counter-app` failed with `Valid cpu: x64, Actual cpu: arm64`. This is because `package.json` lists `@rolldown/binding-linux-x64-gnu`, which only works on Linux x64. I did not change the app. This is a setup issue, not part of my test results, but I wrote it down.

## Product Risks
- **Risk 1:** A button might do the wrong thing (for example, Decrement might not subtract). Users would see a wrong number.
- **Risk 2:** The app has no rules written down for going below 0, so people may expect different things.

## Entry Criteria (when I can start testing)
- I have the app source code.
- The test plan and test cases are written.
- I have a way to run the app and click the buttons.

## Exit Criteria (when I can stop testing)
- All test cases have been run, and every result is recorded.
- Every failed test was repeated at least once.
- Every failure has a defect report.
- No test cases are left unrun.
