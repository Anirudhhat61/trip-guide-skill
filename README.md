# trip-guide

**Tell it your dates, places and budget. It plans the trip like a local guide, and pushes back when you add something that will not work.**

![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-8A63D2.svg)
![Agent Skills: SKILL.md](https://img.shields.io/badge/Agent%20Skills-SKILL.md-0A7B83.svg)
![Never books or pays](https://img.shields.io/badge/books%20or%20pays-never-informational.svg)
![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

You give it dates, places you want, budget and who is travelling. It builds the whole trip, then audits it before showing you: drive times, meals, daylight, queues, check-in and check-out, booking cut-offs, energy across days and insurance. When you ask to add something, it tells you what that displaces and what it costs before it changes the plan.

## See it work

**Real example:** [a 10-day Bali and Nusa Penida plan, audited](examples/bali-10-days.md). The input was built by a chat that added every stop the traveller named. The skill found 17 problems, including four heavy driving days in a row and a 1h20 evening drive that often takes 2 hours or more. It fixed them for about the same money.

**Asking to add something** (illustrative reply, built from the Bali run):

> **You:** Add Tanah Lot sunset on day 2.
>
> **trip-guide:** Fits only by breaking two of your rules. Tanah Lot is about 1h20 each way from your villa, so day 2 becomes a heavy driving day (the third in a row) and you get back about 21:00, after your 21:00 finish and 20:00 dinner limits. It also repeats the sea-temple sunset you already have at Uluwatu on day 3, which comes with the Kecak show.
> Displaces: the Ubud market and the night market.
> Cost: about 3 h of driving and A$14 in tickets for two.
> Recommendation: skip it. If you want it anyway, I can make day 4 a rest day to pay for it. Say "add it anyway" and I will mark day 2 "over limit".

**Every plan ends with a status block:**

> **Decided:** driver instead of rental car. **Changed this time:** day 6 moved after a light day. **Still open:** boat timetable, driver quote. **Confidence:** 75%; to reach 100%: live maps times for days 3, 5 and 6.

## What makes it different

- **Never appends.** Every change is re-solved against the whole trip. It pushes back when a request breaks your limits.
- **Reads the reviews.** It checks Google Maps, Booking.com and Trip.com, and Reddit threads from the last 12 months if you connect a Reddit tool (optional, see below), and shows a one-line "Crowd check" per place. If a site cannot be checked it says "not checked" instead of guessing.
- **Your limits in one file.** `rules.md` holds driving limits, stops per day, buffers, meal times, review thresholds and insurance checks. Edit a number and the skill uses it.
- **Honest times.** Every drive time is labelled checked or estimated. Estimates get +30% for peak, night and mountain traffic.

## Install

Copy the folder into your skills directory:

```bash
mkdir -p ~/.claude/skills
cp -R skills/trip-guide ~/.claude/skills/
```

Or per project: `<project>/.claude/skills/trip-guide/`.

Then ask Claude Code: "plan a 7-day trip to Japan in April, budget A$5,000, two adults".

Works best with a web search tool and a browser. A Google Maps MCP server gives real drive times.

## Optional: Reddit reviews

Reddit blocks most anonymous reading. Without a Reddit tool the skill still builds the trip from Google Maps, Booking.com, Trip.com and web search, and marks Reddit "skipped". It asks once per trip whether you want to set one up.

To add Reddit, one option is an Apify Reddit MCP server (a community actor, billed by Apify to your account, about US$0.02 a search at the time of writing):

1. Create an account at apify.com and copy your API token from "Settings" > "API & Integrations".
2. Store the token in your password manager or system keychain. Never put it in this repo or in a committed file.
3. Make the token available as an environment variable before you start Claude Code, for example on macOS:

```bash
export APIFY_TOKEN="$(security find-generic-password -s apify -a token -w)"
```

4. Add the server to your project's `.mcp.json`. Claude Code expands `${APIFY_TOKEN}` when it starts, so the token is not written to the file:

```json
{
  "mcpServers": {
    "reddit-apify": {
      "type": "http",
      "url": "https://makework36--reddit-mcp-server.apify.actor/mcp",
      "headers": { "Authorization": "Bearer ${APIFY_TOKEN}" }
    }
  }
}
```

5. Start Claude Code, approve the server, and ask "plan a trip to ...". The skill uses Reddit automatically when the server is connected.

Check the actor's current price on Apify before use. You can remove the server at any time; the skill falls back to the other sources.

## Edit your rules

Open `skills/trip-guide/rules.md` and change the defaults (for example the self-drive limit of 3 hours a day).

## Limits

- It plans and drafts only. It never books, pays or messages anyone.
- Reddit, Booking.com, Trip.com and Google Maps may block automated reading (in testing, Reddit and Trip.com attraction pages were blocked; Google Maps loaded only some places). The skill then marks that source "not checked" and never guesses a rating.
- Prices and opening hours change. Confirm before you book.

## Licence

MIT
