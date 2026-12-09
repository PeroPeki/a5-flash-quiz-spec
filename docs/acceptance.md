# Acceptance checklist: Flash Quiz (Task A, Spec-Driven with Spec Kit)

Run on the deployed Netlify URL, once on desktop and once on a phone. Log defects in `telemetry.md`; do not fix them during testing.

| # | Criterion | Steps | Expected result | Desktop | Phone | Notes / defect ID |
|---|---|---|---|---|---|---|
| 1 | Question bank | Play the quiz to the end and count the questions | At least 8 questions, each with 3 to 4 answer options | | | |
| 2 | Timer | Start a question and do not answer; wait until the timer runs out | Timer counts down visibly; on expiry the question is counted as wrong and the quiz moves on | | | |
| 3 | Progress | Answer questions one by one | Progress (e.g. "Question 3 of 8" or bar) updates after every question | | | |
| 4 | Feedback | Answer one question correctly and one wrongly | Correct/incorrect feedback is shown; the right answer is revealed after a wrong pick | | | |
| 5 | Result screen | Finish the quiz | Result screen shows the correct score (x / N), including timed-out questions as wrong | | | |
| 6 | Restart | Press restart on the result screen | Quiz starts again from question 1 with score and timer reset | | | |
| 7 | Responsiveness | Desktop window, then phone (or 375 px in DevTools) | Layout adapts; no horizontal scrolling, overlapping or cut-off text; no console errors | | | |

**Result:** desktop __ / 7, phone __ / 7. Tested by: ______ on ______ (devices/browsers: ______)
