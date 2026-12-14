# Pipeline Leak Finder

A mini prototype that spots sales leads waiting too long for a follow-up. I built it with AI assistance after exploring TheDIco's website.

**Live demo:** https://your-username.github.io/leak-finder/

## What it does

- Flags leads that have passed their follow-up limit
- Ranks leaking leads by deal value
- Shows the money at risk by channel (website, WhatsApp, missed call)
- Drafts a follow-up message or call script from a template
- Lets you add a new lead and filter by channel

## Follow-up limits (my assumptions)

| Channel | Limit |
|---|---|
| Website | 4 hours |
| WhatsApp | 2 hours |
| Missed call | 1 hour |

## Try it

1. Add a high-value missed call that has waited 3 hours.
2. Press **Draft follow-up** on that lead.
3. Press **Mark followed up** and watch the amount at risk drop.

## Built with

HTML, CSS and JavaScript in a single file.

## Limitations

All data is made up, nothing is actually sent, and changes are lost when the page reloads.

## Next steps

- Connect to a real CRM
- Send messages through the WhatsApp Business API
- Add AI call transcription
