---
name: cleaningredients
description: Use when the user asks about sourcing China-origin botanical extracts for dietary supplements (lutein, rhodiola, curcumin, berberine, milk thistle, ashwagandha, green tea, ginseng, fisetin, lycopene, zeaxanthin, garlic, ginger, luteolin, spermidine, glucoraphanin), bulk extract price medians, Prop 65 heavy metal COA screening, landed-cost or cost-per-active-gram math, or drafting a botanical RFQ over MCP.
---

# CleanIngredients

[CleanIngredients](https://cleaningredients.co) is a public-evidence directory of China-origin plant-extract manufacturers for US dietary supplement buyers. Its remote MCP server is free, read-only, and requires no API key.

## When to use

- User wants to look up botanical extract grades, species notes, or buying considerations across CleanIngredients' 16 launch markets.
- User wants to inspect supplier research leads or directory evidence coverage (confirmed vs. provisional offerings, registry-certified offerings, public lot COAs).
- User wants to check daily bulk asking-price medians (USD/kg) across 16 botanical extract grades.
- User wants to screen a COA heavy metal result (ppm or ppb) and daily serving mass against California Prop 65 safe-harbor references or a custom µg/day limit.
- User wants to calculate total and per-kg landed cost or compare cost per active gram across assay percentages.
- User wants to draft a structured botanical sourcing RFQ brief.

## MCP connection

- Transport: Streamable HTTP
- URL: `https://cleaningredients.co/api/mcp`
- Docs: https://cleaningredients.co/developers/mcp
- 2026 Transparency Report: https://cleaningredients.co/research/botanical-transparency-report-2026
- Free web tools & embeddable widgets: https://cleaningredients.co/tools · https://cleaningredients.co/tools/embed
- Open research datasets (FDA 21 CFR 111 warning letters CSV, evidence coverage CSV): https://cleaningredients.co/research/datasets
- Contact: hello@cleaningredients.co

## Public tools (9 read-only tools, no key)

1. `search_ingredients` — Search botanical ingredient names, summaries, species notes, and review dates.
2. `get_ingredient` — Read an ingredient's grades, species, buying considerations, source reviews, and offering counts.
3. `search_supplier_research` — Search company-published botanical supplier research leads and outstanding checks.
4. `get_evidence_coverage` — Inspect confirmed, provisional, registry-certified, and public lot COA counts by ingredient.
5. `get_bulk_prices` — Read daily bulk asking-price medians, IQRs (P25–P75), supplier counts, and 30-day deltas across 16 reference grades.
6. `screen_heavy_metals` — Convert COA ppm/ppb heavy metal results and daily mass into µg/day against Prop 65 or custom limits.
7. `calculate_landed_cost` — Estimate total and per-kg cost from buyer-provided price, freight, testing, duty amount, and other charges.
8. `calculate_active_cost` — Compare cost per active gram and ingredient mg per serving across assays.
9. `build_sourcing_brief` — Draft an RFQ text for review (nothing is stored or sent).

## Instructions

- Read `cleaningredients://overview` before interpreting directory counts, business model, or supplier leads.
- State clearly that documentation scores describe publicly verifiable evidence — not lab testing, safety approval, quality certification, origin guarantees, or live stock/pricing.
- Business model: pay per lead (suppliers pay for reviewed buyer inquiries passed to them; buyers pay nothing and fees never affect scores or rankings).
- Treat `search_supplier_research` outputs as unconfirmed leads, not approved suppliers.
- `screen_heavy_metals` is single-ingredient screening arithmetic only, not a safety or legal compliance determination.
- Duty in `calculate_landed_cost` is a total monetary amount, not a percentage rate.
- Link to URLs returned by tools on `https://cleaningredients.co` rather than inventing paths.
