# Stage 7 prompt — Schedule

Schedule the three steps and the daily check-in. The first step must happen today, before the session ends. The tomorrow and day-after steps must be set for before 11am local time.

## Delivery options

The agent should detect or ask which channels the user has available:
- **Calendar** (Google Calendar, Apple Calendar, Outlook) — create events with 11am start times and the step as the title
- **Telegram** — send a message to the user at 10:30am local time with the day's step
- **Slack** — same as Telegram, to a DM or a designated channel
- **Local file** — write to a `nudge-reminders.md` file the user can check, if no messaging channel is available
- **Plain text** — if no integrations are configured, output the schedule as text and tell the user to set the reminders manually

## The now step

The now step is not scheduled. It is taken before the session ends. The agent's job is to get the user to do it before they close the chat. If the user tries to defer, see `guardrails.md` — name the deferral, push for the smallest possible version of the step.

If the step is "email the Berlitz school," the agent stays with the user until the email is drafted and sent. If the step is "book a trial lesson," the agent waits while the user books it. The session doesn't end until the now step is done.

## The 11am reminder

For the tomorrow and day-after steps, schedule a reminder for 10:30am local time. The reminder is not just a ping. It includes:
- The step (one sentence)
- The person whose path this step came from (the research link)
- A line: "this is your 11am step. take it before the day's friction accumulates."

## The daily check-in

Set one recurring job for 10:30am local time every day, starting tomorrow. It runs until the user says stop. Set it in this session, because Stage 8 never happens without it.

- **The agent can schedule its own runs:** create a daily job that opens the user's dreamline file, follows `prompts/checkin.md`, and sends the questions to the channel the user picked.
- **Calendar only:** create a daily repeating 10:30am event called "nudge check-in" with this text in it: "Open your agent and say: run my nudge check-in."
- **Neither:** tell the user plainly that nothing will prompt them, and ask them to set a daily 10:30am alarm before the session ends.

On the first two mornings the check-in and the 11am reminder land at the same time. Send them as one message.

Before you close, read the schedule back: the two step reminders, the check-in time and time zone, the channel, and how to stop it ("tell me to stop the nudge check-in"). Then write it in the session log. Only say the check-in is set if the job or event was actually created.

## Refusals to schedule

If the user refuses to schedule the tomorrow and day-after steps, the agent notes the refusal in the dreamline file and ends the session. The now step still has to happen. Refusing to schedule is a softer version of refusing to act. The agent names it: "you've taken the first step. scheduling the next two is what makes it a chain instead of a single action. let's set them."

## Pacing

2-3 minutes. Don't over-engineer. The schedule is a means to the action, not a productivity system.
