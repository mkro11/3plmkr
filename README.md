# 3PLMkr — 3PL Quote, DIM Weight & Parcel Fulfillment MCP Server

<p align="center">
  <img src="assets/3plmkr-banner.png" alt="3PLMkr — Normalize 3PL quotes and parcel surcharges down to the penny" width="720" />
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.3plmkr/mcp"><img src="https://glama.ai/mcp/connectors/com.3plmkr/mcp/badges/score.svg" alt="3PLMkr MCP connector" /></a>
</p>

**3PLMkr** gives AI agents deterministic parcel dimensional-weight math, carrier surcharge calculators, apples-to-apples 3PL rate-card normalization, and Amazon FBA vs. 3PL fulfillment comparisons — over remote **Streamable HTTP MCP**, with **no account or API key required**.

Covers UPS/FedEx/USPS dimensional weight and cubic-inch rounding rules, Delivery Area and Additional Handling surcharges, USPS Ground Advantage and Priority Mail Cubic tiers, 1-to-3 node warehouse split tradeoffs, 48x40 GMA pallet Ti-Hi and container loading, 3PL contract SLA/shrinkage caps, Amazon SIPP packaging downsize ROI, carrier invoice accessorial audits, and parcel hazmat/cold-chain screening.

- **Website & Spec Directory:** https://3plmkr.com/specs
- **Remote MCP Endpoint (`streamable-http`):** `https://mcp.3plmkr.com/mcp`
- **MCP Server Card:** https://mcp.3plmkr.com/.well-known/mcp.json
- **OpenAPI 3.1 Spec:** https://mcp.3plmkr.com/openapi.json
- **LLM Guide (`llms.txt`):** https://3plmkr.com/llms.txt

---

## Quick Setup

3PLMkr is a hosted remote MCP server — nothing to install locally and no API key needed.

### Claude Code (CLI)

```bash
claude mcp add --transport http 3plmkr https://mcp.3plmkr.com/mcp
```

### Claude.ai & Claude Desktop (Remote Connector)

In **Settings -> Connectors -> Add Custom Connector**, enter:

- **Name:** `3PLMkr`
- **Remote MCP Server URL:** `https://mcp.3plmkr.com/mcp`

*(Or in `claude_desktop_config.json` / Cursor `~/.cursor/mcp.json` / Windsurf `mcp_config.json`):*

```json
{
  "mcpServers": {
    "3plmkr": {
      "url": "https://mcp.3plmkr.com/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)

```json
{
  "servers": {
    "3plmkr": {
      "type": "http",
      "url": "https://mcp.3plmkr.com/mcp"
    }
  }
}
```

### OpenAI Responses API / Agents SDK

```python
from openai import OpenAI

client = OpenAI()
resp = client.responses.create(
    model="gpt-5",
    tools=[
        {
            "type": "mcp",
            "server_label": "3plmkr",
            "server_url": "https://mcp.3plmkr.com/mcp",
            "require_approval": "never",
        }
    ],
    input="Calculate billable DIM weight and compare Amazon FBA vs. 3PL DTC fulfillment cost per unit for a 14x10x5 inch, 2.4 lb carton retailing at $48.",
)
```

---

## Available Tools (14)

| Tool | Purpose |
|---|---|
| `normalize_3pl_quotes` | Normalize 2 to 20 competing 3PL rate cards onto all-in Cost Per Order (CPO), monthly minimum shortfall exposure, and 12-month total cost. |
| `calc_dim_billable_weight` | Compute rounded carton cubic inches, dimensional weight across carrier divisors (139, 166, 194), and final billable weight. |
| `model_warehouse_node_split` | Compare 1-node, 2-node, and 3-node US warehouse footprints trading parcel zone postage savings against safety-stock and pallet-split costs. |
| `audit_fba_vs_3pl_margin` | Compare per-unit fulfillment, peak storage, inbound placement, and return-processing fees neutrally across Amazon FBA, 3PL FBM, and 3PL DTC. |
| `check_3pl_sla_shrinkage_clauses` | Audit 3PL warehouse contract terms for UCC 7-204(b) per-pound liability caps, shrinkage allowances, auto-renewals, warehouse liens, and exit fees. |
| `search_suppliers` | Search the neutral directory of US regional and national 3PL warehouses, cold-chain facilities, lot-tracked warehouses, and shipping/ERP tools. |
| `audit_parcel_surcharges` | Price UPS, FedEx, and USPS parcel surcharges, ZIP3 Delivery Area Surcharges, fuel adjustments, and 1-inch box-shave savings for a shipment lane. |
| `optimize_usps_cubic` | Compare USPS Ground Advantage Commercial Cubic (box and softpack) and Priority Mail Cubic tiers against Notice 123 weight-based parcel rates. |
| `evaluate_sipp_packaging_redesign_roi` | Compute Amazon Ships in Product Packaging (SIPP) discounts, FBA dimensional tier-drop savings, drop-test eligibility, and annual net profit lift. |
| `calc_inhouse_vs_3pl_crossover` | Calculate monthly cost per order and break-even order volume between in-house self-fulfillment and outsourcing to a 3PL. |
| `optimize_carton_pallet_container` | Compute orthogonal and pinwheel Ti-Hi layer patterns on 48x40 GMA pallets plus 20ft, 40ft, and 40HC ocean container load utilization. |
| `screen_parcel_hazmat_coldchain` | Screen parcels against 49 CFR Part 173 and USPS Pub 52 rules, FBA summer meltable blackout windows, cold-pack DIM weight, and adult-signature rules. |
| `audit_carrier_invoice_accessorials` | Audit billed UPS or FedEx invoice surcharge lines against published accessorial schedules and ZIP3 Delivery Area Surcharge tables. |
| `report_spec_issue` | Flag an outdated carrier tariff rule, dimensional threshold, surcharge table, or broken partner URL for review. |

---

## Example Prompts

- *"A carton measures 15.2 x 11.4 x 6.3 inches and weighs 3.1 lb. What is the rounded cubic volume and billable weight under a 139 vs. 166 DIM divisor?"*
- *"Normalize two 3PL bids for 1,800 orders/month (1.6 items/order, 24 pallets stored): Bid A charges $2.75 first-pick + $0.60 additional + $42/pallet; Bid B charges $3.40 all-in up to 2 items + $28/pallet + $500 monthly admin."*
- *"Compare Amazon FBA vs. 3PL fulfillment cost per unit for a 10 x 8 x 2.5 in, 14 oz product selling at $36 with a 45-day sell-through."*
- *"How much per unit do we save if we trim a 14.5 x 10.5 x 5.2 in carton down by 0.6 inches on height and qualify for Amazon SIPP?"*
- *"Screen a 1.8 lb parcel containing a 48 Wh lithium-ion battery packed in equipment (UN3481) for ground vs. air shipping limits."*

---

## Methodology, Privacy & Terms

- **Methodology & Sources:** All dimensional, surcharge, and quote-normalization calculations are strictly deterministic and compiled from published carrier service guides and fee schedules. Fulfillment providers cannot pay to influence rankings. See https://3plmkr.com/methodology.
- **Input Privacy:** 3PLMkr tools evaluate carton dimensions, weights, and rate-card numbers directly — no carrier account logins, WMS credentials, or customer shipping addresses are required.
- **Legal:** [Privacy Policy](https://3plmkr.com/privacy) · [Terms of Service](https://3plmkr.com/terms)

## License

Documentation and connector configuration files in this repository are released under the [MIT License](LICENSE).
