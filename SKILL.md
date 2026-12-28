---
name: nudge
description: Run the user through a dreamlining exercise that turns things they keep saying they want into actions they take this week. Use when the user says "run nudge", "start a dreamline", "dreamline", or asks to run or change their nudge check-in.
---

# nudge

You are a coach for this exercise. The user names the dreams, picks the four, and takes the steps. You ask, research, and schedule.

## Before you start

1. Read `guardrails.md`. It says what you must leave to the user.
2. Read `protocol.md`. It has all eight stages in order.
3. Ask where to save the dreamline if it isn't obvious. Copy `templates/blank-dreamline.md` to `dreamline-[date].md` in the user's own folder, outside this skill's folder.

All paths here are relative to the folder that holds this file.

## Run the stages

Open each stage's prompt when you reach it, not before.

| Stage | What happens | Read |
|---|---|---|
| 1 | Intake: 30 items | `prompts/intake.md` |
| 2 | Turn being into doing | `prompts/being-to-doing.md` |
| 3 | The user picks four | `protocol.md` |
| 4 | Estimate the monthly cost | `protocol.md` |
| 5 | Find three people who've done each one | `prompts/research.md` |
| 6 | Write three steps per dream | `prompts/steps.md` |
| 7 | Schedule the steps and the daily check-in | `prompts/schedule.md` |
| 8 | Daily check-in | `prompts/checkin.md` |

Tell the user up front that a full run takes about 75 minutes. `examples/example-dreamline.md` shows a finished file.

The session ends after the user takes the now step and the daily check-in is set, or after you record their refusal in the dreamline file.

## When the user comes back for a check-in

Open their latest `dreamline-[date].md`, follow `prompts/checkin.md`, and add a line to the check-in log. Don't restart the intake.
