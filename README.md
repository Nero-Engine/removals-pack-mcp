# Removals Pack

Free tools a UK removals firm or man and van business's AI assistant uses on the job: move volume, boxes and van or lorry size, a crew, hours and price range quote between two postcodes, storage unit size and cost, and a customer moving checklist.

**Endpoint:** `https://removals-pack.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://removals-pack.nerolabs.workers.dev/docs
**Privacy:** https://removals-pack.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Removals Pack can do. Lists Removals Pack's tools, item and room allowances, vehicles, default rates and what it deliberately does not do. |
| `estimate_move_volume` | Move volume, boxes and vehicle. Sizes a move from a property type ("3 bed semi"), a list of rooms or an item list (or any mix). |
| `quote_move` | Move quote: crew, hours and price range. Prices a move between two UK postcodes. |
| `storage_estimate` | Storage unit size and cost. Works out storage for a move: the self storage unit in square feet (from 10 to 500 sq ft) or the number of removals storage containers, with the monthly and total cost from the firm's own rate. |
| `move_checklist` | Customer moving checklist. Makes a customer facing moving checklist from 8 weeks before to after the move, in plain words the firm can send as it is: decluttering, boxes, parking and lift booking, utilities, Royal Mail redirection, council tax, DVLA licence and V5C, electoral registe... |
| `trade_profile` | Check the removals firm's business details. Checks the removals firm's own business details (Nero Trade Profile v1: trading name, Companies House number, trade body and number such as BAR or NGRS, postcode, contact, Nero Work services) and returns them cleaned, with a stable `nero_trade_ref` computed... |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http removals-pack https://removals-pack.nerolabs.workers.dev/mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "removals-pack": { "type": "http", "url": "https://removals-pack.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "How much van space do I need for a 3 bed semi with a piano, and how many boxes?"
- "Quote a 2 bed flat move from LS6 2AA, second floor no lift, to YO1 7HH, with fragile packing, at 28 pounds an hour a man."
- "Make a moving checklist I can send my customer, moving on 18 December into a flat with a lift."

## Good to know

- Built for UK removals firms and man and van businesses. Every answer shows its working and sources and lists what the trade must check. The trade doing the work stays responsible for it.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Volumes, times and prices are indicative estimates, not a survey. Every default rate is labelled in the answer; pass your own.
- Distances are a straight line between postcode map points (postcodes.io, Office for National Statistics, Open Government Licence) times 1.3, not a routed drive.

## Privacy

What is kept, what is never kept, and how to get data deleted: https://removals-pack.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
