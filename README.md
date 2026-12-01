# Voucher Magpie for Gemini CLI

Ask Gemini CLI for a discount code and get live, checked codes and deals from 23,000+ shops in the UK, the USA and 40 more countries. 50% of [Voucher Magpie](https://vouchermagpie.co.uk)'s commission can go to the charity, club or school you pick. Free, no account needed.

## Install

```bash
gemini extensions install https://github.com/mikedodd/voucher-magpie-gemini
```

Then start `gemini` and ask:

- "Find me a working discount code for trainers"
- "What are this week's best deals on toys?"
- "Any student or key worker discounts on laptops?"
- "Plan my Black Friday shopping: a coat, some LEGO and a tent"
- "How much has my charity raised?"

Tell it which charity, club or school you want to support, and the links it gives you support that cause.

## What it does

This extension connects Gemini CLI to the Voucher Magpie MCP server at `https://mcp.vouchermagpie.co.uk/mcp` (Streamable HTTP, no token or headers) and adds a short `GEMINI.md` describing the server's parameters.

## Privacy

Voucher Magpie only sees what the assistant searches its codes for, never your conversation.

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

---

Voucher Magpie is a trading name of Digital Gnome Ltd. Questions: hello@vouchermagpie.co.uk
