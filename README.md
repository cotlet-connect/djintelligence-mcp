# DJ Intelligence API integration and MCP server: connect DJ Intelligence to ChatGPT, Claude and any AI agent

**DJ Intelligence API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your DJ Intelligence account.** DJ Intelligence has no official MCP server and no ChatGPT or Claude app (its only integration is Zapier on the Premium and Enterprise plans) (checked 28 Nov 2026). Cotlet.dev connects your own signed-in DJ Intelligence account to any AI agent, so you ask in plain words and the AI helps you list unanswered inquiries, find planning forms not filled, chase unsigned contracts and deposits, show balances due, list quotes that did not book.

## What you can ask

> List everyone who checked a date and filled the contact form in the last 14 days, with the date they asked for, the event type and whether I answered. Draft a reply for each open one. Send nothing yet.

> List events in the next 60 days where the planning forms or the timeline are not completed, who owes what, and draft a reminder for each couple. Send nothing yet.

> List events with an unsigned contract or an unpaid deposit, with the event date and amount, and draft a reminder for each. Send nothing yet.

> Show events in the next 3 weeks with a balance still due, the due date and the client, and prepare a payment reminder for each. Send nothing yet.

> For Saturday's wedding list the songs the couple marked must play and do not play, the timeline moments and the guest requests, in one printable page.

## What owners of DJ and event companies who run bookings in the DJ Intelligence manage area ask their AI to do in DJ Intelligence

From owners of DJ and event companies who run bookings in the DJ Intelligence manage area' posts on Reddit, forums, review sites and the DJ Intelligence help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Inquiries from the availability checker | "List everyone who checked a date and filled the contact form in the last 14 days, with the date they asked for, the event type and whether I answered. Draft a reply for each open one. Send nothing yet." | Daily |
| Planning forms the couple has not filled | "List events in the next 60 days where the planning forms or the timeline are not completed, who owes what, and draft a reminder for each couple. Send nothing yet." | Weekly |
| Contracts to sign and deposits to pay | "List events with an unsigned contract or an unpaid deposit, with the event date and amount, and draft a reminder for each. Send nothing yet." | Weekly |
| Final payments due before the event | "Show events in the next 3 weeks with a balance still due, the due date and the client, and prepare a payment reminder for each. Send nothing yet." | Weekly |
| Must play and do not play lists for Saturday | "For Saturday's wedding list the songs the couple marked must play and do not play, the timeline moments and the guest requests, in one printable page." | When you ask |
| Who works which event | "List next month's events with the staff assigned, the call time and the venue, and flag events with nobody assigned or a person booked twice." | When you ask |
| Instant quotes that did not book | "List instant quotes generated in the last 30 days that did not turn into an event, with the date, the package and the total, and draft a follow-up for the top ten. Send nothing yet." | Weekly |
| Revenue and event numbers for the year | "Give me events and revenue by month and by event type for this year compared with last year, and the most popular dates." | Monthly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## DJ Intelligence API

DJ Intelligence has no REST API with a key; its only integration is Zapier on the Premium and Enterprise plans with a paid Zapier account (checked 28 Nov 2026). With Cotlet.dev you build your own DJ Intelligence API: show your AI agent a job once in your signed-in DJ Intelligence account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/djintelligence

Endpoints you can build in a few minutes (none of them exists until you build it):

- `open-inquiries`: Date checks and contact forms with no reply yet
- `unsigned-or-unpaid`: Events with an unsigned contract or an unpaid deposit
- `quiet-instant-quotes`: Instant quotes that did not book after N days
- `balances-due`: Events with a balance due in the next weeks
- `incomplete-planning-forms`: Events with planning forms or a timeline not completed
- `reminder-drafts`: Prepare a reminder for one couple after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/open-inquiries`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its DJ Intelligence tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"djintelligence":{"command":"uvx","args":["djintelligence-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t djintelligence-mcp .
docker run -i --rm -e COTLET_API_KEY djintelligence-mcp
```

Tools: `djintelligence_guide`, `djintelligence_status`, `djintelligence_open`, `djintelligence_read`, `djintelligence_click`, `djintelligence_type`, `djintelligence_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install djintelligence-mcp        # or run it once: uvx djintelligence-mcp connect
djintelligence-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 djintelligence_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 djintelligence_agent.py status    # is DJ Intelligence ready in your Cotlet.dev account
python3 djintelligence_agent.py guide     # DJ Intelligence screens and sign-in link
python3 djintelligence_agent.py read      # open DJ Intelligence, read the page, close the browser
python3 djintelligence_agent.py tools     # list Cotlet.dev tools
python3 djintelligence_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in DJ Intelligence

These are real jobs DJ Intelligence users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in DJ Intelligence account.

### Inquiries and quotes

#### Can AI list everyone who checked a date in DJ Intelligence and draft a reply for each open inquiry?

Yes. DJ Intelligence collects them in Prospect Management and Received Web Forms. With Cotlet, ChatGPT or Claude reads those in your signed-in account, lists who checked a date in the last 14 days with the date asked, the event type and whether you answered, and drafts a reply for each open one. Nothing is sent until you say yes.

Ask your agent: "List who checked a date in DJ Intelligence in the last 14 days, with date asked, event type and whether I answered, and draft a reply for each open one."

As an API endpoint: Yes. Save the open inquiry list as an endpoint in Cotlet and call it every morning from n8n, Make, Zapier or a script.

#### Can AI find instant quotes that did not book in DJ Intelligence and draft a follow-up?

Yes. DJ Intelligence has an Instant Quote feature. With Cotlet, ChatGPT or Claude reads the quotes of the last 30 days in your signed-in account, lists those that did not turn into an event with the date, package and total, and drafts a follow-up for the top ten. Nothing is sent until you say yes.

Ask your agent: "List DJ Intelligence instant quotes from the last 30 days that did not turn into an event, with date, package and total, and draft a follow-up for the top ten."

As an API endpoint: Yes. Save the quiet quote list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can ChatGPT or Claude send DJ Intelligence reminders to my couples?

Yes. DJ Intelligence has Automated Emails and Texts of its own. With Cotlet, your agent sends a reminder to a couple from your signed-in account, and a cloud automation can do it daily for open planning forms. Payments stay blocked. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Draft a reminder in DJ Intelligence for this couple about their open planning form and show it to me. Do not send it."

### Planning forms and music

#### Can AI list the planning forms my couples have not filled in DJ Intelligence and remind them?

Yes. DJ Intelligence has Planning Forms and an Event Portal for the couple. With Cotlet, ChatGPT or Claude reads your events in your signed-in account, lists those in the next 60 days with a planning form or timeline not completed and who owes what, and drafts a reminder for each couple. Nothing is sent until you say yes.

Ask your agent: "List DJ Intelligence events in the next 60 days where the planning forms or timeline are not completed, who owes what, and draft a reminder for each couple."

As an API endpoint: Yes. Save the open forms list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can AI give me one printable page of must play and do not play songs for Saturday in DJ Intelligence?

Yes. DJ Intelligence lets you view, print or download event forms such as the timeline and request lists. With Cotlet, ChatGPT or Claude reads the music playlist, the timeline moments and the guest requests of Saturday's wedding in your signed-in account and puts them on one printable page. Nothing changes.

Ask your agent: "For Saturday's wedding in DJ Intelligence list the songs marked must play and do not play, the timeline moments and the guest requests in one printable page."

### Contracts and payments

#### Can AI list events in DJ Intelligence with an unsigned contract or an unpaid deposit?

Yes. DJ Intelligence has custom PDFs with e-signatures and a Financial Management section. With Cotlet, ChatGPT or Claude reads them in your signed-in account, lists events with an unsigned contract or an unpaid deposit with the event date and amount, and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List DJ Intelligence events with an unsigned contract or an unpaid deposit, with event date and amount, and draft a reminder for each."

As an API endpoint: Yes. Save the unsigned or unpaid list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can AI show which DJ Intelligence events have a final payment due soon and prepare reminders?

Yes. DJ Intelligence can send automated emails and texts, and its Financial Management shows what is owed. With Cotlet, ChatGPT or Claude lists events in the next 3 weeks with a balance due, the due date and the client, and prepares a payment reminder for each. Nothing is sent until you say yes.

Ask your agent: "Show DJ Intelligence events in the next 3 weeks with a balance still due, the due date and the client, and prepare a payment reminder for each."

As an API endpoint: Yes. Save the balance list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

### Staff and numbers

#### Can AI show who works which event in DJ Intelligence and flag gaps or double bookings?

Yes. DJ Intelligence has Staff Management and a Calendar View. With Cotlet, ChatGPT or Claude reads next month's events in your signed-in account with the staff assigned, the call time and the venue, and flags events with nobody assigned or a person booked twice. Nothing changes.

Ask your agent: "List next month's DJ Intelligence events with staff assigned, call time and venue, and flag events with nobody assigned or a person booked twice."

As an API endpoint: Yes. Save the staff check as an endpoint in Cotlet and call it every Friday from n8n, Make or a script.

#### Can AI give me my revenue and event numbers for the year from DJ Intelligence?

Yes. DJ Intelligence has Event Statistics and Financial Management. With Cotlet, ChatGPT or Claude reads them in your signed-in account and gives you events and revenue by month and by event type for this year next to last year, and the most popular dates. Nothing changes.

Ask your agent: "Give me DJ Intelligence events and revenue by month and by event type for this year compared with last year, and the most popular dates."

As an API endpoint: Yes. Save the yearly numbers as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script.

## Questions from DJ Intelligence users

**Does DJ Intelligence have an API?**

DJ Intelligence has no REST API with a key; its only integration is Zapier on the Premium and Enterprise plans with a paid Zapier account (checked 28 Nov 2026). With Cotlet.dev you build your own DJ Intelligence API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/djintelligence

**How do I connect DJ Intelligence to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to DJ Intelligence once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no DJ Intelligence API key.

**Is there a way to use Claude with DJ Intelligence?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own DJ Intelligence account.

**Is there a DJ Intelligence MCP server?**

DJ Intelligence has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own DJ Intelligence account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does DJ Intelligence have an API or MCP server I can use for my DJ business?**

DJ Intelligence has no official MCP server and no API with a key. Its only integration is Zapier on the Premium and Enterprise plans (checked 28 Nov 2026). Cotlet.dev works in your DJ Intelligence account in a browser, with no key.

**Can ChatGPT or Claude message my couples in DJ Intelligence?**

It prepares the message and shows it to you. A message to a couple waits for your approval, and payments stay blocked.

## Find it on

- [DJ Intelligence on Cotlet.dev](https://cotlet.dev/integrations/mcp/djintelligence?utm_source=github&utm_medium=readme&utm_campaign=djintelligence&utm_content=find)
- [PyPI package djintelligence-mcp](https://pypi.org/project/djintelligence-mcp/)
- [Odel](https://odel.app/modules/cotlet/djintelligence)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/djintelligence/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/djintelligence?utm_source=github&utm_medium=readme&utm_campaign=djintelligence

Start free: https://cotlet.dev/signup?app=djintelligence&utm_source=github&utm_medium=readme&utm_campaign=djintelligence
