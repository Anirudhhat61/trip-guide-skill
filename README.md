# trip-guide

A Claude Code skill that plans trips like a local guide instead of a list-builder.

You give it dates, places you want, budget and who is travelling. It builds the whole trip, then audits it before showing you: drive times, meals, daylight, queues, check-in and check-out, booking cut-offs, energy across days and insurance. When you ask to add something, it tells you what that displaces and what it costs before it changes the plan.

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

Then ask Claude Code: "plan a trip to Bali, 22 to 31 January, budget A$4,500, two adults".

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
