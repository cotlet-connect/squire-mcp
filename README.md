# Squire API integration and MCP server: connect Squire to ChatGPT, Claude and any AI agent

Squire API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in Squire account: the shop schedule, barbers, clients, sales, payouts, commission and booth rent, on the same screens your login opens. No developer and no Squire API key needed. Cotlet is independent and is not affiliated with Squire.

**Does Squire have an API or an MCP server?** Squire has no public API and no public API documentation (checked 23 Nov 2026), and no Zapier app (the Zapier app page returns 404). Its built-in connections are Google booking, the Facebook and Instagram Book Now button, a website booking widget and Stripe. Squire has no MCP server and no ChatGPT or Claude app; its own AI (Operator phone agent, Engage, a beta Reporting Assistant) works inside Squire. Its help center says Squire does not yet support a fully hybrid commission and booth-rent setup.

## What barbershop owners ask their AI to do in Squire

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Payout check | "Compare each barber's Squire payout this week with the services and tips they did, and show any gap." | Weekly |
| Commission and booth rent | "Work out this week's pay for each barber: commission for some, booth rent due for the others." | Weekly |
| Sales per barber for your accountant | "Export last week's sales per barber, with tips and processing fees, to a spreadsheet for my accountant." | Weekly |
| Morning summary | "Send me today's schedule per barber, open slots and yesterday's sales." | Daily |
| Repeat no-shows | "List clients who no-showed twice in 90 days so I can set them to pre-pay only." | Weekly |
| Win-back texts | "List clients who have not been back in 6 weeks and draft a text to each. Send nothing yet." | Weekly |
| Double bookings with Square | "Check my Square bookings against my Squire calendar and block the times that overlap. Show me first." | Daily |
| Book, move or cancel | "Move Jay's 3 pm client to Thursday at 11 and tell me if Jay is free." | When a client asks |
| Booth rent reminders | "List booth renters who are overdue this week and draft a reminder for each." | Weekly |
| Sales in Google Sheets | "Put each day's sales per barber in my Google Sheet." | Your own endpoint, called from Google Sheets |
| Leaving Squire | "Export my full client list with visit history before I cancel." | Once |

Your AI asks you before it sends, books or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own Squire API, built with Cotlet

Squire gives you no public API and no Zapier app. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, QuickBooks, Gusto, Zapier, Make, n8n, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `schedule-for-day` | appointments for a date per barber, with open slots |
| `sales-by-barber` | services, tips and processing fees per barber for a period |
| `payouts` | payouts per barber for a period |
| `no-shows` | clients with no-shows in a period, with the count |
| `lapsed-clients` | clients with no visit for the weeks you name |
| `block-time` | blocks a time on a barber's calendar (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/schedule-for-day \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=squire

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to Squire once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repository is a small MCP server for clients that only start local processes. It speaks MCP over stdio, lists the 11 Squire tools without any key, and forwards every tool call to the hosted Cotlet.dev server as `squire_read` or `squire_write`. The hosted URL above stays the recommended setup. Python 3.10+, no dependencies.

```bash
# COTLET_API_KEY holds your Cotlet API key
claude mcp add squire -e COTLET_API_KEY="$COTLET_API_KEY" -- \
  uvx --from git+https://github.com/cotlet-connect/squire-mcp squire-mcp
```

`mcp.json` in this repository has the same server for clients that read a JSON config. Or with Docker:

```bash
docker build -t squire-mcp .
docker run -i --rm -e COTLET_API_KEY squire-mcp
```

Without `COTLET_API_KEY` a tool call answers with where to create a key.

## Command line

```bash
python3 squire_agent.py connect                     # hosted setup for Claude Code, Cursor, Codex and chat apps
python3 squire_agent.py tools                       # the 11 Squire tools
python3 squire_agent.py call list_barbers           # run one tool through Cotlet.dev
python3 squire_agent.py call list_appointments '{"date_from": "2026-11-16"}'
python3 squire_agent.py serve                       # stdio MCP server (same as no argument)
```

## Does Squire have an API or MCP server?

No. Squire has no MCP server, no public API and no developer docs (checked 28 Oct 2026). Zapier, n8n and Pipedream have no Squire app, and clients can be exported by hand from Commander only as a snapshot. On GitHub, repos named squire-mcp are coding tools of the same name, not servers for Squire barbershops. Cotlet runs 11 Squire tools hosted, over MCP for agents and REST for scripts.

## Privacy and access

- **What Cotlet stores:** your logged-in Commander profile, AES-256-GCM encrypted, in Finland. Never the password.
- **What your agent gets:** 11 Squire tools. No cookie, no login.
- **What the session sees:** what your Commander login sees: the whole shop for an owner, one chair for a barber.
- **What no tool touches:** checkout, cards on file, tips, deposits, booth rent and payouts.
- **If Squire asks for a code:** you type it in yourself.
- **How to cut access:** disable for agents, reset the browser or delete the key. The next call fails.

Client phone numbers and emails sit in the same Commander login, so give the agent a Squire user that sees only what it needs. Read Squire's terms in your own browser and look for rules on bots, automated access and shared logins before you connect.

## Price

10 credits per successful call, MCP or REST, and 50 credits a day for the Cloud Browser. One price for every barber in the shop. Only successful calls use credits; failed calls and timeouts cost nothing. Credit packs start at 5,000 credits for $29. Your Squire plan is billed by Squire as before. [Full pricing](https://cotlet.dev/pricing?utm_source=github&utm_medium=readme&utm_campaign=squire)

## Questions from Squire shop owners
**Does Squire have a public API?**

No. Squire has no public API and no public API documentation (checked 23 Nov 2026). With Cotlet you build your own endpoints in your signed-in Squire account and call them from Google Sheets, Zapier, Make or n8n.

**How do I connect Squire to Zapier or Google Sheets?**

Squire has no Zapier app. Build a `sales-by-barber` or `schedule-for-day` endpoint with Cotlet and call it from Zapier, Make or Google Sheets on a schedule.

**Can AI check whether each barber's Squire payout matches what the shop earned?**

Yes. Your AI compares each barber's payout with the services, tips and fees in your reports and shows any gap, so you know what to raise with Squire.

**How do I run payroll for commission barbers and booth renters on Squire?**

Squire's help center says it does not yet support a fully hybrid setup. Your AI works out commission for some barbers and booth rent due for the others from your Squire reports, in one spreadsheet.

**I use Square and Squire. How do I stop double bookings?**

Your AI checks your Square bookings against your Squire calendar and blocks the overlapping times in Squire after your OK.

**Is there an official Squire MCP server or ChatGPT app?**

No. Squire's own AI works inside Squire. Cotlet is an unofficial MCP server for the ChatGPT and Claude apps and any MCP client.

**How do I export my Squire client list before I cancel?**

Your AI downloads your clients with visit history from the screens your owner login opens, into one spreadsheet.

## Find it on

- [Squire MCP server on Cotlet.dev](https://cotlet.dev/integrations/squire-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=squire&utm_content=find)
- [Does Squire have an API or MCP server?](https://cotlet.dev/api-mcp-status/squire?utm_source=github&utm_medium=readme&utm_campaign=squire&utm_content=find)
- [PyPI package squire-mcp](https://pypi.org/project/squire-mcp/)

## More barbershop and beauty apps on Cotlet

- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [StyleSeat MCP](https://github.com/cotlet-connect/styleseat-mcp)
- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
