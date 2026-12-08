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

## What you can ask your AI to do in Squire

These are real jobs Squire users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Squire account.

### Payouts and commissions

#### Can AI check every week whether each barber's Squire payout matches what the shop earned?

Yes. Squire says its Commission Payout and Deposits reports will not always match, because cash, tips, fees, discounts and gift cards change the final figure. With Cotlet, your agent reads both reports in your signed-in Squire, lines them up per barber and explains each gap.

Ask your agent: "Compare last week's Squire Commission Payout report with the Deposits report for each barber and explain every difference."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get the gaps by email.

#### Can AI write the message to Squire support about missing payout money, since their support is slow?

Yes. With Cotlet, your agent reads the payout and deposit lines in your signed-in Squire, finds the missing amount and drafts a message to Squire support with the dates and figures, so you do not have to dig through reports. You send it yourself.

Ask your agent: "Find the Squire deposits that do not match this month's barber payouts and draft a short message to Squire support with dates and amounts."

#### How do I calculate weekly commission payouts for six barbers when half of them rent a booth in Squire?

Partly. Squire does not yet support a fully hybrid setup, so shops with commission and rental barbers need workarounds from the onboarding specialist or CSM. With Cotlet, your agent reads the Commission Payout report and each rental in your signed-in Squire and builds one table of what each barber is owed or owes.

Ask your agent: "Build one table from last week's Squire reports: commission owed to each commission barber and booth rent due from each renter."

As an API endpoint: Yes. Save the weekly table as an endpoint in Cotlet that returns JSON per barber, and pass it to your payroll tool from n8n or Make.

#### How do I automate booth rent reminders and see who is overdue in Squire?

Yes. Squire's Rent Collect charges weekly booth rent on the Executive or Titan plan and shows who is overdue. With Cotlet, an automation reads that list every week in the cloud and sends a reminder to each overdue barber. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List the barbers who are overdue on booth rent in Squire and draft a short reminder for each one."

As an API endpoint: Yes. Save the overdue list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I let cash clients pay in person and avoid the client booking fee in Squire?

Not on its own. Prepayments is Squire's default and stays on for your shop. Paying at the appointment is switched on by your onboarding specialist or Support, and no self-serve switch is described. With Cotlet, your agent can draft that request to Support for you to send.

Ask your agent: "Draft a message to Squire Support asking them to let my clients pay at the appointment as well as online. Include my shop name."

#### Can AI tell me which Squire clients no-showed twice and should be set to pre-pay only?

Partly. In Squire you mark a no-show in Past Appointments and can set the client to pre-pay only at that moment. Your CSM or Support has to turn the setting on first, which Cotlet cannot do. Once it is on, Cotlet lists clients with two or more no-shows and sets them. Nothing changes until you say yes.

Ask your agent: "List Squire clients with two or more no-shows and show me who is not yet set to pre-pay only. Change nothing yet."

As an API endpoint: Yes. Save the repeat no-show list as an endpoint in Cotlet and call it every week from n8n, Make or Zapier.

### Accounting and sheets

#### How do I connect Squire to QuickBooks so weekly barber payouts and processing fees are booked without retyping?

Yes. Squire's help centre shows no QuickBooks link; the Commission Payout report only exports to CSV. With Cotlet, your agent reads the payouts and fees in your signed-in Squire and enters them in QuickBooks, signed in in the same Cloud Browser. Nothing is entered until you say yes.

Ask your agent: "Take last week's barber payouts and processing fees from Squire and enter them in QuickBooks. Show me the entries before you save."

As an API endpoint: Yes. Save the weekly payout read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I get Squire sales per barber into Google Sheets every day?

Yes. Squire's Reports in the Commander web app export many reports by hand, and shop owners see the whole shop. With Cotlet, your agent opens the sales reports in your signed-in Squire, reads sales per barber and adds them to a Google Sheet or a CSV. Nothing is added until you say yes.

Ask your agent: "Read yesterday's Squire sales per barber and add one row per barber to my Google Sheet with date, services, tips and total."

As an API endpoint: Yes. Save the daily sales read as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to fill the sheet.

#### How do I connect Squire to Zapier, Make or n8n so new bookings and no-shows land in a Google Sheet?

Yes. Squire has no Zapier app, and its help centre shows no API page. With Cotlet, your agent reads the day's appointments and no-shows in your signed-in Squire and adds them as rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Read today's Squire appointments and any marked no-show and add one row each to my Google Sheet with client, barber, service and time."

As an API endpoint: Yes. Save the daily read as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### How do I get a morning schedule and sales summary from Squire sent to me every day?

Yes. Squire's Daily Summary is a download you start by hand from the Register. With Cotlet, your agent reads today's calendar and yesterday's sales in your signed-in Squire and gives you a short summary in the chat.

Ask your agent: "Show me today's Squire appointments by barber and yesterday's sales and tips in a short morning summary."

As an API endpoint: Yes. Save the summary as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to send it by email or Slack.

### Clients and messages

#### Can AI write and send a win-back text to Squire clients who have not been back in 6 weeks?

Yes. Squire's Engage tab needs a verified bank account and reaches a client once every 30 days with the same campaign. With Cotlet, an automation finds clients not seen in 6 weeks every week and sends each a win-back text. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List Squire clients with no visit in 6 weeks and nothing booked, and draft a short win-back text for each."

As an API endpoint: Yes. Save the lapsed-client list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I connect Squire to a texting or email tool so I can message clients outside Squire?

Yes. Squire's Clients tab downloads the list as a CSV by email and has no texting or email link. With Cotlet, your agent reads the client list in your signed-in Squire and adds the contacts to your texting or email tool, signed in in the same Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Take my Squire client list and add every client with a phone or email to my email tool as a contact with their name."

As an API endpoint: Yes. Save the client read as an endpoint in Cotlet and call it weekly from n8n or Make to keep your email tool up to date.

#### How do I export my full client list from Squire before I cancel?

Yes. In Squire, the Clients tab has Download full list, which emails you a CSV; the help page does not say which notes or history it holds. With Cotlet, your agent also reads each client's page in your signed-in Squire and saves notes and visits. Rental barbers see only their own clients.

Ask your agent: "Save every Squire client with phone, email, notes and last visit date to one CSV file I can keep."

#### How do I import my clients from Booksy, Square or theCut into Squire without losing history?

Partly. Squire's help centre shows no self-serve file import. With Cotlet, your agent adds clients to Squire one by one from your spreadsheet, names and contact details only. Past visits stay in your old app. Nothing is created until you say yes.

Ask your agent: "Take the clients in this spreadsheet and add each one to Squire with name, phone and email. Show me the first five before you start."

### Schedule and AI front desk

#### I use Square on my own and Squire through my shop. How do I stop double bookings between the two apps?

Yes. Squire has no link to Square. It can block time from the Commander mobile calendar. With Cotlet, an automation compares your Square bookings with your Squire calendar every 15 minutes in the cloud and blocks the overlapping times in Squire. Nothing is blocked until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Compare my Square bookings with my Squire calendar for next week and block the Squire times that overlap. Show me the list first."

As an API endpoint: Yes. Save the overlap check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### Can an AI agent book, reschedule and cancel appointments in Squire for my shop?

Yes. Squire's own Operator books, moves and cancels for clients by phone, text or chat, as a $99 a month add-on in the US and Canada. With Cotlet, ChatGPT or Claude books, moves and cancels appointments in your signed-in Squire calendar. Nothing changes until you say yes, then it does it itself.

Ask your agent: "Move this afternoon's Squire appointments for Dre to Leo where Leo is free. Show me the list and wait for my OK."

#### Can AI answer my shop's phone and book clients into Squire, and what does it cost?

Not on its own. Squire's Operator answers calls, texts and chat in the US and Canada and books into the calendar, for a $99 a month add-on on top of your plan. Cotlet does not answer calls. With Cotlet, your agent can check the calendar and book a client you name. Nothing is booked until you say yes.

Ask your agent: "Check the Squire calendar for the next free haircut slot with Dre after 17:00 on Friday and book Jay M. there."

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
