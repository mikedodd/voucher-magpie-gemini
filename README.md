# Voucher Magpie for Gemini CLI

Ask Gemini CLI for a discount code and get live, checked codes and deals from 23,000+ shops in the UK ([Voucher Magpie](https://vouchermagpie.co.uk)), the USA and 40 more countries ([Promo Magpie](https://promomagpie.com)). Every offer comes from the shop itself or its official affiliate programme, with its terms, its end date and when it was last checked.

Pick a charity, club or school and 50% of our commission on what you buy through the links goes to it, at no cost to you. Free, no account or API key needed.

## Install

```bash
gemini extensions install https://github.com/mikedodd/voucher-magpie-gemini
```

Then start `gemini` and ask:

- "Find me a working discount code for trainers"
- "What deals are there on Mountain Warehouse?"
- "Any student or key worker discounts on laptops?"
- "Plan my Black Friday shopping: a coat, some LEGO and a tent"
- "I want my shopping to support Cancer Research UK"

## Commands

| Command | What it does |
|---|---|
| `/magpie:deals <what or shop> [country]` | Codes and deals for a product, category or shop |
| `/magpie:store <shop> [country]` | A shop's offers, delivery, returns and discount schemes |
| `/magpie:ending [what] [country]` | What runs out soonest |
| `/magpie:cause <name>` | Choose the charity, club or school your links support |

## Tools

The extension connects Gemini CLI to the Voucher Magpie MCP server at `https://mcp.vouchermagpie.co.uk/mcp` (Streamable HTTP, no token or headers).

| Tool | What it does |
|---|---|
| `search_offers` | Codes and deals for a product, category or shop, by relevance, ending soonest, newest or most popular |
| `get_store_offers` | One shop's offers, delivery, returns and discount schemes |
| `list_stores` | Shops by category or by saving |
| `list_charities` | Charities, clubs and schools you can support |
| `choose_charity` | Confirm a cause, what it has raised, and its slug for your links |
| `get_charity` | A cause's details and what it has raised |

`country` is a two-letter code (`uk`, `us`, `de`, `fr`, `es`, `it`, `nl`, `ie`, `au`, `ca`, `jp`…) and defaults to `uk`. Links in results are tracked links to the shop, and a code is shown on the page its link opens. Codes can stop working.

## Privacy

The server receives only the parameters of each tool call (what you searched for, the country and the cause), never your conversation. Full details: [privacy policy](https://vouchermagpie.co.uk/privacy#ai-assistants).

## Manual setup

Prefer not to install an extension? Add this to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "voucher-magpie": {
      "httpUrl": "https://mcp.vouchermagpie.co.uk/mcp"
    }
  }
}
```

## Update / remove

```bash
gemini extensions update voucher-magpie
gemini extensions uninstall voucher-magpie
```

## Also in

Claude and ChatGPT: see [vouchermagpie.co.uk/ai-assistant](https://vouchermagpie.co.uk/ai-assistant).

---

Voucher Magpie and Promo Magpie are trading names of Digital Gnome Ltd. [Terms](https://vouchermagpie.co.uk/terms) · [Support](https://vouchermagpie.co.uk/contact) · hello@vouchermagpie.co.uk
