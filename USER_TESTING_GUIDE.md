# CampusCue — User Testing Guide

## Purpose
This guide supports genuine, small-scale usability testing of the CampusCue event-planning prototype. Do not claim that testing took place unless a real person actually tried it.

## Quick test
1. Open `index.html` in a browser.
2. Ask a student or event organiser to create a plan for an upcoming or hypothetical college event.
3. Ask them to explore Overview, Run of show, Responsibilities, Risk check and Checklist.
4. Observe where they hesitate or ask questions. Do not lead them toward positive feedback.
5. Ask:
   - What was easiest to understand?
   - What was confusing or missing?
   - Would this help with planning a college event? Why or why not?
   - What one change would make it more useful?

## Record actual feedback
For each tester, record their response in your own words, with their permission. Use initials or an anonymous label if preferred. Never invent names, quotations, results or dates.

| Tester | What worked | What was confusing | Suggested improvement | Date |
|---|---|---|---|---|
| Not yet tested | — | — | — | — |

## Iteration log
Only record changes that were actually made after receiving feedback.

| Feedback received | Change made | Status |
|---|---|---|
| No feedback recorded yet | No feedback-based changes claimed | Pending |

## Current limitations
- Demo mode uses a predefined sample plan and is not a trained AI model.
- Live AI mode requires a Gemini API key and calls the API directly from the browser. This is suitable only for a demonstration; production use should keep keys on a secure backend.
- Generated schedules, responsibilities and risk suggestions require human review.
- Feedback entered in the prototype is stored only in the current browser session and can be exported as CSV.
