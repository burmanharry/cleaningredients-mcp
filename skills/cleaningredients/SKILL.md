---
name: cleaningredients
description: Use when the user asks about sourcing China-origin botanical extracts for dietary supplements (e.g., lutein, rhodiola, curcumin, berberine, milk thistle, ashwagandha, green tea extract, ginseng, fisetin, lycopene, zeaxanthin, garlic extract), comparing supplier documentation, calculating landed cost or cost per active gram, or drafting a botanical RFQ over MCP.
---

# CleanIngredients

[CleanIngredients](https://cleaningredients.co) is a public-evidence directory of China-origin plant-extract manufacturers for US dietary supplement buyers. Its remote MCP server is free, read-only, and requires no API key.

## When to use

- User wants to look up botanical extract grades, species notes, or buying considerations across CleanIngredients' 16 launch markets.
- User wants to inspect supplier research leads or directory evidence coverage (confirmed vs. provisional offerings, registry-certified offerings, public lot COAs).
- User wants to calculate total and per-kg landed cost or compare cost per active gram across different assay percentages.
- User wants to draft a structured botanical sourcing RFQ brief.

## MCP connection

- Transport: Streamable HTTP
- URL: `https://cleaningredients.co/api/mcp`
- Docs: https://cleaningredients.co/developers/mcp
- Free web tools (COA checker, Prop 65 / USP `<2232>` heavy metal calculator, scorecard): https://cleaningredients.co/tools
- Open research datasets (FDA 21 CFR 111 warning letters CSV, evidence coverage CSV): https://cleaningredients.co/research/datasets
- Contact: hello@cleaningredients.co

## Public tools (no key)

1. `search_ingredients` — Search botanical ingredient names, summaries, species notes, and review dates.
2. `get_ingredient` — Read an ingredient's grades, species, buying considerations, source reviews, and offering counts.
3. `search_supplier_research` — Search company-published botanical supplier research leads and outstanding checks.
4. `get_evidence_coverage` — Inspect confirmed, provisional, registry-certified, and public lot COA counts by ingredient.
5. `calculate_landed_cost` — Estimate total and per-kg cost from buyer-provided price, freight, testing, duty amount, and other charges.
6. `calculate_active_cost` — Compare cost per active gram and ingredient mg per serving across assays.
7. `build_sourcing_brief` — Draft an RFQ text for review (nothing is stored or sent).

## Instructions

- Read `cleaningredients://overview` before interpreting directory counts or supplier leads.
- State clearly that documentation scores describe publicly verifiable evidence — not lab testing, safety approval, quality certification, origin guarantees, or live stock/pricing.
- Treat `search_supplier_research` outputs as unconfirmed leads, not approved suppliers.
- Duty in `calculate_landed_cost` is a total monetary amount, not a percentage rate.
- Link to URLs returned by tools on `https://cleaningredients.co` rather than inventing paths.
