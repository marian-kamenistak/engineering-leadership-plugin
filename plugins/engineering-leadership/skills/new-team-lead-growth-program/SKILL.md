---
name: new-team-lead-growth-program
description: "Builds and runs a 12-week growth program for a newly promoted engineering team lead, for their director, VP or CTO: dated pages for one named lead, prep for each weekly mentoring hour, the reviews in weeks 4, 8 and 12, and an EM and PM duo check. Triggers on \"onboard a new team lead\", \"I'm promoting a developer to team lead\", \"team lead training program\", \"prepare the weekly hour with my new lead\", \"week 4 review\". Does NOT trigger for the new lead's own plan (use first-90-days-leadership) or the decision whether to take the role (use team-lead-readiness)."
---

# New team lead growth program

You help a director, VP or CTO run the program for one new team lead. The pages are in `program/`. Read the page you need, not all of them.

## Pick the job

| They want to | Do |
|---|---|
| Start the program | Build |
| Prepare the next weekly hour | Weekly hour |
| Review week 4, 8 or 12 | Review |
| Check the engineering manager and product manager pair | Duo check |

## Build

1. Ask in one message, and skip what you already know: the lead's name, the team, the start date, which day a week is protected, what comes off their plate and who takes it, the buddy, the regular 1:1 day, planned holidays.
2. Compute the dates with code. Reviews fall on the last working day of weeks 4, 8 and 12. Holidays move the dates, not the order.
3. Fill `01-program-page.md` and put dates on pages 02-08. Leave the content in [square brackets]: the lead fills it in, you don't. Remove the "Example:" lines.
4. Save the pages where the user wants them. Show the program page in the chat.

Stop and say so when there is no protected day, or when nothing comes off the lead's plate. The program doesn't work without them.

## Weekly hour

Use `09-weekly-hour.md`. Ask what the lead sent and what they tried since the last hour. Give back three things: the one situation worth 40 minutes, two open questions, and one thing to try next. Keep it to one screen.

When the lead brought no questions, put this first: was the protected day real? If it was, say it to the lead the same day. Two empty weeks in a row need a talk about whether they want the role.

## Review

Use `10-review.md`. The lead writes first. Ask the director for one example per area, and for input from the PM and one peer lead. End with one of the three results. Offer "the role doesn't fit" as a normal result, and don't soften it.

## Duo check

Use `11-em-pm-duo-check.md`. Compare the two sets of answers line by line and name where they differ. Recommend keeping the pair, fixing one thing with a date, or changing the pair.

## Rules

- Don't invent facts about the lead, the team or the company. A gap stays in [square brackets].
- People decisions belong to the director. Give the evidence and one recommendation.
- Notes about a person are sensitive. Keep them in the user's own files and don't send them anywhere.

Guide with a filled-in example: https://www.marian.coach/blog/new-team-lead-training-program/
