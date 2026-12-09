# CleanIngredients MCP & Open Datasets

Remote [Model Context Protocol](https://modelcontextprotocol.io) server and CC BY 4.0 research datasets for [CleanIngredients](https://cleaningredients.co), a public-evidence directory of China-origin plant-extract manufacturers for US dietary supplement buyers.

CleanIngredients' MCP server at `https://cleaningredients.co/api/mcp` is free, read-only, and requires no API key or account. It exposes botanical ingredient evidence across 16 launch markets, company-published supplier research leads, directory evidence-coverage counts, landed-cost and active-ingredient cost calculators, and an RFQ brief drafter.

- **Server URL:** `https://cleaningredients.co/api/mcp` (Streamable HTTP)
- **MCP docs:** https://cleaningredients.co/developers/mcp
- **Directory:** https://cleaningredients.co/ingredients
- **Free buyer tools:** https://cleaningredients.co/tools
- **Research datasets:** https://cleaningredients.co/research/datasets
- **Methodology:** https://cleaningredients.co/methodology
- **Privacy:** https://cleaningredients.co/privacy
- **Terms:** https://cleaningredients.co/terms
- **Contact:** hello@cleaningredients.co
- **Repository:** https://github.com/burmanharry/cleaningredients-mcp
- **Registry name:** `io.github.burmanharry/cleaningredients`
- **License:** MIT (listing manifests); CC BY 4.0 (`datasets/`)

This repository is the public listing package and open-data mirror (registry manifests, client install snippets, agent skill, and research CSVs). It is not the CleanIngredients application source code.

## Scope & evidence notice

Research leads are not confirmed suppliers or available offers. Documentation scores describe publicly verifiable evidence — never independent lab testing, product safety, quality approval, origin guarantee, price, or availability. No inquiry, email, or order is submitted by MCP tools.

## Public tools (no key required)

- `search_ingredients` — Search CleanIngredients botanical names, summaries, species notes, research stages, and review dates.
- `get_ingredient` — Read a botanical's grades, species notes, buying considerations, source reviews, and confirmed/provisional offering counts.
- `search_supplier_research` — Search company-published botanical supplier research leads with source URLs and outstanding checks.
- `get_evidence_coverage` — Inspect directory coverage counts (confirmed, provisional, registry-certified, and public lot COA offerings) across launch ingredients.
- `calculate_landed_cost` — Estimate total and per-kg landed cost from buyer-provided price, freight, testing, duty, and other charges.
- `calculate_active_cost` — Compare cost per active gram and ingredient mg per serving across assay percentages.
- `build_sourcing_brief` — Generate an RFQ draft text for review. Nothing is saved or sent.

**Resource:** `cleaningredients://overview` — Scope, methodology version, and evidence limits.

## Connect (no API key)

### Claude Code

```bash
claude mcp add --transport http cleaningredients https://cleaningredients.co/api/mcp
```

### Cursor (`.cursor/mcp.json`) or project `.mcp.json`

```json
{
  "mcpServers": {
    "cleaningredients": {
      "type": "http",
      "url": "https://cleaningredients.co/api/mcp"
    }
  }
}
```

### Claude.ai / Claude Desktop / ChatGPT

Add a custom connector / remote MCP server using Streamable HTTP URL:

```text
https://cleaningredients.co/api/mcp
```

### Gemini CLI

This repository includes `gemini-extension.json` and `GEMINI.md` configured for `https://cleaningredients.co/api/mcp`.

## Open datasets (`datasets/`)

This repository mirrors two public CleanIngredients CSV releases under **CC BY 4.0** (cite CleanIngredients with a link to the canonical study or dataset catalog at https://cleaningredients.co/research/datasets):

1. **FDA 21 CFR Part 111 Ingredient-Testing Warning Letters (2021–2026)** — `datasets/fda-warning-letters/letters.csv` and `summary-by-year.csv` (2,595 non-tobacco FDA warning letters scanned; 58 citing 21 CFR Part 111; 41 citing 21 CFR 111.75; 14 referencing COAs alongside 111.75). Canonical study: https://cleaningredients.co/research/fda-warning-letters-supplement-ingredient-testing
2. **Botanical Sourcing Evidence Coverage Snapshot** — `datasets/evidence-coverage/cleaningredients-evidence-coverage.csv` (16 launch botanical markets: source reviews, unique URLs, confirmed/provisional offerings, live registry-certified offerings, and public lot COAs). Canonical report: https://cleaningredients.co/research/evidence-coverage

## Listing files

| File | Consumer |
| --- | --- |
| `server.json` | Official MCP Registry (`registry.modelcontextprotocol.io`) |
| `glama.json` | Glama |
| `plugin.json` | Agent Plugins / Cursor Directory |
| `.cursor-plugin/plugin.json` | Cursor Directory and Cursor Marketplace |
| `.claude-plugin/plugin.json` | Claude Code plugin |
| `mcp.json`, `.mcp.json` | MCP clients |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI |
| `skills/cleaningredients/SKILL.md` | Agent skill crawlers (`skills.sh`, Claude Code, Cursor) |
| `CITATION.cff` | GitHub / Zenodo DOI citation metadata |

## Categories / tags

Supply chain, procurement, dietary supplements, botanical extracts, COA, 21 CFR 111, FDA warning letters, heavy metals, Proposition 65, landed cost, RFQ, China sourcing, MCP.
