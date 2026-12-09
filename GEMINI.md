# CleanIngredients MCP Extension

Use the `cleaningredients` MCP server (`https://cleaningredients.co/api/mcp`) when answering questions about sourcing China-origin plant extracts for dietary supplements, checking botanical specifications, calculating landed cost or cost per active gram, or drafting a botanical RFQ brief.

## Key rules

- Always call `search_ingredients` before `get_ingredient` or `build_sourcing_brief` to confirm the exact slug.
- State clearly that transparency scores and source reviews describe documented public evidence, never independent lab testing, safety approval, quality certification, stock availability, or live pricing.
- Research leads returned by `search_supplier_research` are unconfirmed leads with outstanding evidence checks.
- All MCP tools are read-only and never submit inquiries, send emails, or place orders.
- Link to canonical pages on `https://cleaningredients.co` returned by the tools.
