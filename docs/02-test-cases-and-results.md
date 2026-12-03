# Test Cases and Results

The app starts with the count at 0. Buttons: Increment, Decrement, Reset.

| ID | Starting state | Actions | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC-01 | App just loaded | Look at the page | Shows "Count: 0" | Showed "Count: 0" | **Pass** |
| TC-02 | Count is 0 | Click Increment once | Shows "Count: 1" | Showed "Count: 1" | **Pass** |
| TC-03 (sequence) | Count is 1 | Click Increment 3 times, then click Reset | After the 3 clicks the count is 4. After Reset it shows "Count: 0" | After Reset showed "Count: 0" | **Pass** |
| TC-04 (sequence) | Count is 0 | Click Increment 3 times, then click Decrement once | Shows "Count: 2" | Showed "Count: 4" | **Fail** |
| TC-05 | Count is 0 | Click Decrement once | The count does not go up. It should be -1 (or stay at 0 if the team decides the count cannot go below 0) | Showed "Count: 1" | **Fail** |

## Repeating the failed tests
| Test | Run 1 | Run 2 | Reproducible? |
|---|---|---|---|
| TC-04 | Count: 4 | Count: 4 | Yes, 2 out of 2 |
| TC-05 | Count: 1 | Count: 1 | Yes, 2 out of 2 |

## Notes
- TC-04 and TC-05 fail for the same reason: pressing Decrement makes the number go **up**.
- For TC-05, the app has no written rule about going below 0. Either answer (-1 or stay at 0) would be okay, but going up is wrong either way.
- I found this in the code too: in `src/App.tsx` the Decrement button uses `setCount(count + 1)` when it should use `setCount(count - 1)`. I ran the tests first, then looked at the code to explain the cause.
