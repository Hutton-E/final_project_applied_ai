# Source Documentation

## Dataset

Filename:

```text
nike_inventory_data.csv
```

The dataset contains 100 synthetic inventory allocation scenarios for a
premium competitive-running shoe. It is not confidential Nike data and does
not represent actual Nike sales, margins, inventory, or demand forecasts.

## Dataset Construction

The notebook generates the dataset using:

- Six shoe sizes: 7, 7.5, 8, 8.5, 9, and 9.5.
- Three sales channels: Nike Direct, Nike retail, and wholesale.
- A total inventory supply of 1,200 shoes per scenario.
- Synthetic size- and channel-level demand.
- Channel-specific contribution margins.
- Channel-specific handling costs.
- Leftover inventory markdown penalties.
- Randomized allocation scenarios generated with a fixed random seed.

The fixed random seed makes the dataset reproducible.

## Phase 2 Threshold Rationale

The numerical thresholds are transparent modeling assumptions calibrated to
the synthetic 1,200-unit launch scenario. They are not claims about Nike's
confidential operating data.

| Threshold | Model Value | Rationale |
|---|---:|---|
| Total inventory | 1,200 units | Fixed by the synthetic production-run design. |
| Nike Direct capacity | 650 units | Limits channel concentration and represents a modeled direct-channel capacity. |
| Nike Retail capacity | 450 units | Represents a modeled store-channel capacity during the planning period. |
| Wholesale capacity | 500 units | Represents modeled partner capacity and preserves wholesale coverage. |
| Baseline distribution budget | $5,500 | A conservative planning cap above the modeled handling-cost range; stress-tested at lower budgets. |
| Minimum fulfillment | 66.5% | Set between the two Phase 1 frontier outcomes, 66.36% and 66.74%, so one frontier option is rejected under normal operations. |

The public sources establish business context for these assumptions. They do
not publish the synthetic thresholds used by this educational model.

## Key Columns

| Column | Description |
|---|---|
| `scenario_id` | Unique identifier for an allocation scenario |
| `nike_direct_size_*` | Nike Direct allocation by shoe size |
| `nike_retail_size_*` | Nike retail allocation by shoe size |
| `wholesale_size_*` | Wholesale allocation by shoe size |
| `total_inventory` | Total inventory available |
| `fulfilled_units` | Total units fulfilled against forecast demand |
| `forecast_demand` | Total forecast demand |
| `leftover_units` | Units remaining after demand is fulfilled |
| `contribution_profit` | Estimated contribution profit |
| `fulfillment_rate` | Average fulfillment rate across sales channels |

## Business Context Sources

### Nike, Inc. 2025 Form 10-K

Nike's annual report documents Nike Direct, retail operations, and wholesale
accounts. It also discusses inventory risk, including write-downs and
discounted sales when inventory exceeds demand.

Source:

https://investors.nike.com/_assets/_f65cd4cb8d896815ad96a7c33329dc45/nike/db/950/9330/annual_report/Nike-Inc-2025_10K+.pdf

### Nike Alphafly 3 Product Page

The product page demonstrates that premium competitive-running footwear is
sold across multiple shoe sizes. This supports modeling size-level demand and
availability.

Source:

https://www.nike.com/t/alphafly-3-mens-road-racing-shoes-RzhVjP/CZ9177-100

### World Athletics Competition and Technical Rules

World Athletics rules provide regulatory context for approved
competitive-running footwear. The notebook represents this requirement as a
compliance gate.

Source:

https://worldathletics.org/about-iaaf/documents/book-of-rules

## Limitations

The model is designed for education and portfolio demonstration. It does not
represent actual Nike internal data, forecasts, contracts, pricing, or
operational constraints. Thresholds should be replaced with validated
company data before operational use.
