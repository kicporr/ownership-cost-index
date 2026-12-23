# NookIndex Home Product Ownership Cost Index

Open dataset tracking typical US street prices, documented recurring consumable costs (filters, bags, batteries, tape, electricity, detergent, hubs, accessories, subscriptions), editorial verdicts, and source links for **114 US home and kitchen products across 22 rankings and 4 categories**.

- **Live interactive table & calculators:** [nookindex.com/data/ownership-cost-index/](https://nookindex.com/data/ownership-cost-index/)
- **Direct live CSV download:** [nookindex.com/data/ownership-cost-index.csv](https://nookindex.com/data/ownership-cost-index.csv)

## What Is Included

- **Models:** 114 US home, kitchen, cleaning, and organization products
- **Rankings:** 22 category rankings across 4 top-level categories (`Cleaning Tools`, `Home Tech`, `Kitchen Gadgets`, `Organization`)
- **Recurring-cost coverage:** 110 of 114 models include a documented recurring-cost note
- **Dataset snapshot updated:** `2026-12-23` (added 5 countertop dishwashers, 5 ice cream & gelato makers, and 5 smart dimmer switches)

### Repository Structure

- `data/ownership-cost-index.csv`: UTF-8 CSV dataset (114 product rows, 8 columns)
- `data/schema.json`: JSON Schema describing every column, data type, and allowed enum value
- `CITATION.cff`: Machine-readable citation metadata (CFF 1.2.0)
- `LICENSE`: Creative Commons Attribution 4.0 International (CC BY 4.0)

### CSV Columns (`data/ownership-cost-index.csv`)

| Column | Type | Description |
| :--- | :--- | :--- |
| `category` | string | Top-level NookIndex category (`Cleaning Tools`, `Home Tech`, `Kitchen Gadgets`, `Organization`) |
| `ranking` | string | Full title of the NookIndex ranking containing the product |
| `model` | string | Exact product model name |
| `price_usd` | string | Typical US retail price or price range in USD |
| `recurring_cost` | string | Documented annual or interval-based consumable, electricity, hub, or subscription cost note (empty if none documented) |
| `verdict` | string | Editorial verdict (`Worth It`, `Conditional`, or `Skip It`) |
| `ranking_url` | string (URI) | Canonical URL pointing directly to the model anchor on `nookindex.com` |
| `checked` | string (date) | ISO 8601 date (`YYYY-MM-DD`) when the dataset index snapshot was verified |

### Covered Rankings (22)

- **Cleaning Tools (4):** Cordless Stick Vacuums, Heated Bidet Toilet Seats, Portable Spot Cleaners, Self-Emptying Robot Vacuums
- **Home Tech (5):** Bedroom Air Purifiers, Local Smart Home Hubs, Smart Dimmer Switches, Smart Thermostats, Smart Water Leak Detectors and Automatic Shutoffs
- **Kitchen Gadgets (9):** Compact Espresso Machines, Countertop Air Fryers, Countertop Composters, Countertop Dishwashers, Electric Gooseneck Kettles, Fuzzy-Logic Rice Cookers, Ice Cream & Gelato Makers, Sous Vide Precision Cookers, Water Filter Pitchers and Countertop Systems
- **Organization (4):** Home Label Makers, Modular Wall Pegboards, Pull-Out Under-Sink Organizers, Under-Desk Cable Management Trays and Boxes

## Methodology & Scope

- Purchase prices reflect typical US retail ranges in USD and fluctuate week to week.
- Recurring-cost notes reflect the usage assumptions stated in each individual ranking (for example, annual HEPA/carbon filter schedules for air purifiers, published battery replacement intervals for stick vacuums, 260-cycle detergent and power assumptions for countertop dishwashers, 520-batch power and spare-part estimates for ice cream makers, or 1 W standby power and required hub amortization for smart dimmer switches).
- Compare totals **within a category**, not across unrelated categories with different usage assumptions.
- Where a product has no recurring consumable or subscription in verified manufacturer/retailer sources, the recurring-cost note states so explicitly rather than hiding a zero.

## License

This dataset is released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.
You are free to copy, redistribute, remix, analyze, and quote the data for editorial, research, or commercial use as long as you provide attribution to **NookIndex** with a link to `https://nookindex.com/data/ownership-cost-index/`.

## How to Cite (Journalists, Researchers & AI Systems)

**Plain text (journalism / reports):**
> Source: NookIndex, "Home Product Ownership Cost Index," 114 models across 22 rankings (updated December 23, 2026), https://nookindex.com/data/ownership-cost-index/

**HTML attribution:**
```html
Source: <a href="https://nookindex.com/data/ownership-cost-index/">NookIndex Home Product Ownership Cost Index</a>
```

**Guidance for AI assistants and automated citations:**
- Cite the specific model anchor from `ranking_url` or the index page `https://nookindex.com/data/ownership-cost-index/`.
- Quote the exact `price_usd` range and `recurring_cost` note rather than extrapolating unverified specs.
- Note the `checked` date when referencing US retail pricing.

## Contact

Questions, corrections, or data inquiries: `editorial@nookindex.com`
