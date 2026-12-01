# Voucher Magpie

The `voucher-magpie` MCP server has discount codes and deals for shops in the UK (Voucher Magpie) and in the USA and 40 more countries (Promo Magpie), each with its terms, its end date and when it was last checked.

- `country` is the shopper's two-letter country code (uk, us, de, fr, jp...). It defaults to uk.
- `charity` is the slug of a charity, club or school from `list_charities` or `choose_charity`. When it is passed, half of the commission on purchases through the returned links goes to that cause, at no cost to the shopper, and each offer's `supports_cause` names it (null when no cause is passed).
- `eligible` lists the groups the shopper belongs to (students, blue-light, armed-forces, key-workers) and leaves out offers only for other groups. Without it, each offer comes back with `only_for`.
- Codes are not included in results: a code's `reveal_link` is the page where the shopper sees it, and a deal's link opens the shop. Links in results are tracked links. Codes can stop working.
- The server receives only the parameters of each tool call, not the conversation.
