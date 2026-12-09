# Acceptance checklist: Flash Quiz (Task A, Spec-Driven with Spec Kit)

One item per acceptance criterion in the assignment (Section 2, Task A). Run on the deployed Netlify URL, once on desktop and once on a phone. Log defects in `telemetry.md`; do not fix them during testing.

| # | Criterion | How to check | Expected result | Desktop | Phone | Notes / defect ID |
|---|---|---|---|---|---|---|
| 1 | At least 8 multiple-choice questions | Play the quiz to the end and count the questions | At least 8 questions in total | | | |
| 2 | One question at a time, 3 to 4 options | Look at every question screen | Exactly one question is shown at a time, each with 3 or 4 options | | | |
| 3 | Countdown timer; time-out is wrong | Start a question, do not answer, wait for the timer to expire | Timer counts down visibly; on expiry the question counts as wrong and the quiz moves on | | | |
| 4 | Progress indicator | Answer questions one by one | Progress (e.g. "3/8" or a bar) updates after every question | | | |
| 5 | Immediate feedback | Answer one question correctly and one wrongly | Correct / incorrect feedback appears right after answering | | | |
| 6 | Final score and restart | Finish the quiz, check the score, press restart | Score shows the correct number of right answers (time-outs count as wrong); restart begins a new quiz with score and timer reset | | | |
| 7 | Attractive and responsive | Desktop window, then phone (or 375 px in DevTools) | Looks clean; layout adapts; no horizontal scrolling, overlap or cut-off text | | | |

**Result:** desktop __ / 7, phone __ / 7. Tested by: ______ on ______ (devices/browsers: ______)
