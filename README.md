# trip-guide

A Claude Code skill that plans trips like a local guide instead of a list-builder.

You give it dates, places you want, budget and who is travelling. It builds the whole trip, then audits it before showing you: drive times, meals, daylight, queues, check-in and check-out, booking cut-offs, energy across days and insurance. When you ask to add something, it tells you what that displaces and what it costs before it changes the plan.

## What makes it different

- **Never appends.** Every change is re-solved against the whole trip. It pushes back when a request breaks your limits.
- **Reads the reviews.** It checks Reddit threads from the last 12 months, Google Maps, Booking.com and Trip.com, and shows a one-line "Crowd check" per place. If a site cannot be checked it says "not checked" instead of guessing.
- **Your limits in one file.** `rules.md` holds driving limits, stops per day, buffers, meal times, review thresholds and insurance checks. Edit a number and the skill uses it.
- **Honest times.** Every drive time is labelled checked or estimated. Estimates get +30% for peak, night and mountain traffic.

## Install

Copy the folder into your skills directory:

```bash
mkdir -p ~/.claude/skills
cp -R skills/trip-guide ~/.claude/skills/
```

Or per project: `<project>/.claude/skills/trip-guide/`.

Then ask Claude Code: "plan a trip to Bali, 22 to 31 January, budget A$4,500, two adults".

Works best with a web search tool and a browser. A Google Maps MCP server gives real drive times.

## Edit your rules

Open `skills/trip-guide/rules.md` and change the defaults (for example the self-drive limit of 3 hours a day).

## Limits

- It plans and drafts only. It never books, pays or messages anyone.
- Reddit, Booking.com, Trip.com and Google Maps may block automated reading (in testing, Reddit and Trip.com attraction pages were blocked; Google Maps loaded only some places). The skill then marks that source "not checked" and never guesses a rating.
- Prices and opening hours change. Confirm before you book.

## Licence

MIT
