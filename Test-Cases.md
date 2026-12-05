# Meadgard Demo – Test Cases

## Overview

This document contains eight manually executed test cases based on two play sessions of the Meadgard demo.

## Test Environment

- Game: Meadgard Demo (Oddiko)
- Platform: Laptop
- Controller: Wired EvoFox One S
- Mode: 3-player online co-op
- Testing duration: Approximately 95 minutes

## Test Execution

| Test ID | Testing Area | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC-01 | Co-op / Adventure | Started an adventure with all three players | Every player sees the direction to the objective | Only the host saw it | Fail |
| TC-02 | Controller | Played the full demo using a controller | All actions work | Everything worked | Pass |
| TC-03 | Controller | Looked for controller settings in the menu | Controller settings are shown | No controller settings found in the game | Fail |
| TC-04 | Stability | Played co-op for approximately 95 minutes with three players | No crashes or freezes | No crashes or bugs noticed | Pass |
| TC-05 | Adventure | Died during an adventure and was revived | Player can be revived | Revived with approximately 3 of 6 health | Pass |
| TC-06 | Adventure | Fought enemies during adventures | Combat works and feels fair | Combat felt good | Pass |
| TC-07 | Tavern | Served drinks, food and customers while the tavern was full | Gold coin thief is easy to notice | Sometimes could not see the thief | Fail |
| TC-08 | Movement | Carried a barrel | Character can move while carrying | Movement was slower while carrying it, probably because of weight | Pass |

## Execution Summary

| Status | Count |
|---|---:|
| Passed | 5 |
| Failed | 3 |
| Total | 8 |

## Additional Notes

- TC-01 identified a multiplayer objective-marker issue.
- TC-03 identified missing controller settings and in-game controller information.
- TC-07 identified a visibility/usability issue involving the gold coin thief.
- TC-08 was marked Pass because movement remained possible while carrying the barrel.

**Testing Type:** Manual Testing  
**Execution Status:** Completed for the documented test cases
