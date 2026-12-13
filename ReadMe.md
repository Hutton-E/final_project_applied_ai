# Nike Competitive-Running Inventory Allocation Decision Support System

## Project Overview

This project develops a multi-objective optimization and decision-support system for allocating a limited supply of premium competitive-running shoes across Nike Direct, Nike retail stores, and wholesale running retailers.

The project has two phases:

1. Phase 1 identifies mathematically efficient inventory allocations using Pareto frontier analysis.
2. Phase 2 adds business constraints, scenario-based decision logic, and explainable recommendations.

The dataset is synthetic and is intended for educational and portfolio demonstration purposes. It does not represent confidential Nike data.

## Business Problem

Nike must decide how to distribute limited inventory across sales channels and shoe sizes.

Allocating more inventory to higher-margin channels can improve profitability, but it may reduce product availability in other channels. Allocating additional inventory to improve availability can also create leftover inventory and markdown costs.

The decision-support system evaluates these competing priorities and identifies recommendations that are both mathematically efficient and operationally feasible.

## Objectives

- **Objective 1:** Maximize contribution profit.
- **Objective 2:** Maximize customer service quality, measured as the average fulfillment rate across Nike Direct, Nike retail, and wholesale channels.

## Dataset

The project uses a synthetic dataset containing 100 inventory allocation scenarios.

The dataset includes:

- Six competitive-running shoe sizes.
- Three distribution channels.
- A fixed inventory supply of 1,200 shoes.
- Forecast demand by shoe size and sales channel.
- Channel contribution margins.
- Handling costs.
- Leftover inventory markdown penalties.

Dataset location:

```text
data/nike_inventory_data.csv
```

Additional data and source information is available in:

```text
data/SOURCE_DOCUMENTATION.md
```

## Methodology

### Phase 1: Multi-Objective Optimization

1. Generate 100 synthetic inventory allocation scenarios.
2. Validate and explore the dataset.
3. Calculate contribution profit and customer fulfillment.
4. Identify Pareto-optimal and dominated solutions.
5. Analyze dominated solutions.
6. Identify strategic frontier points.
7. Visualize the tradeoffs between business objectives.
8. Interpret the results from a business perspective.

### Phase 2: Decision Support Agent

9. Calculate channel-level allocation and distribution cost metrics.
10. Define inventory, capacity, budget, fulfillment, and compliance constraints.
11. Filter the Pareto frontier into feasible and infeasible solutions.
12. Rank feasible solutions using scenario-specific heuristic logic.
13. Test normal operations, budget cuts, demand surges, and competitive pressure.
14. Generate executive explanations and what-if analysis.
15. Produce a final recommendation and executive summary visualization.

## Phase 1 Results and Findings

The Phase 1 model evaluated 100 inventory allocation scenarios and identified two Pareto-optimal solutions.

### Pareto-Optimal Results

| Scenario | Contribution Profit | Fulfillment Rate |
| -------- | ------------------: | ---------------: |
| 2 | $52,916.00 | 66.36% |
| 79 | $45,941.00 | 66.74% |

Scenario 2 provides the highest contribution profit, while Scenario 79 achieves the highest customer fulfillment rate.

Scenario 79 improves fulfillment by approximately 0.38 percentage points compared with Scenario 2, while Scenario 2 generates $6,975 more contribution profit.

### Strategic Allocation Comparison

| Strategy | Scenario | Nike Direct | Nike Retail | Wholesale |
| -------- | -------: | ----------: | ----------: | --------: |
| Balanced | 2 | 606 | 260 | 334 |
| Equity | 2 | 606 | 260 | 334 |
| Profit Priority | 2 | 606 | 260 | 334 |
| Customer Service Priority | 79 | 293 | 410 | 497 |
| Custom Weighted (70/30) | 2 | 606 | 260 | 334 |

Each strategy allocates the full inventory supply of 1,200 shoes.

## Phase 2: Constraint-Aware Decision Support Agent

Phase 2 extends the Phase 1 optimization engine by adding business constraints, scenario-based decision logic, and explainable recommendations.

The Phase 2 agent transforms the mathematical Pareto frontier into a practical decision-support system. Instead of showing every mathematically efficient solution, the agent identifies which solutions are operationally feasible and recommends the best option for a specific business situation.

The Phase 2 architecture contains three stages:

1. **Pareto identification:** Find efficient tradeoffs between profit and fulfillment.
2. **Constraint filtering:** Remove options that violate business requirements.
3. **Heuristic selection:** Rank feasible options according to scenario priorities.

### Business Constraints

The model applies five business requirements.

#### Inventory Constraint

Every allocation must use no more than the available production supply of 1,200 shoes.

#### Channel Capacity Constraint

| Channel | Capacity |
| -------- | -------: |
| Nike Direct | 650 |
| Nike Retail | 450 |
| Wholesale | 500 |

These limits represent channel-level storage, sales, and partner capacity during the planning period.

#### Distribution Budget Constraint

Each allocation must remain within the baseline distribution budget of $5,500.

| Channel | Handling Cost per Shoe |
| -------- | ---------------------: |
| Nike Direct | $3.50 |
| Nike Retail | $4.00 |
| Wholesale | $2.50 |

#### Minimum Fulfillment Constraint

The baseline recommendation must achieve at least 66.5% fulfillment. This requirement protects customer availability for a premium competitive-running product.

#### Product Compliance Constraint

The model includes a product-compliance gate based on the assumption that the modeled competitive-running shoe remains approved under applicable World Athletics footwear requirements.

The compliance requirement is represented as a pass/fail business gate rather than a numerical optimization objective.

### Constraint Filtering Results

The Phase 1 Pareto frontier contained two solutions. The Phase 2 fulfillment requirement eliminated one of those solutions.

| Result | Count |
| -------- | ----: |
| Pareto solutions | 2 |
| Feasible Pareto solutions | 1 |
| Eliminated Pareto solutions | 1 |

The eliminated solution failed the minimum fulfillment requirement. The remaining solution satisfied the inventory, channel capacity, distribution budget, fulfillment, and compliance constraints.

The constraint filtering visualization is saved at:

```text
images/phase2_constraint_filtering.png
```

### Decision Agent Logic

The `DecisionAgent` ranks feasible solutions using three business criteria:

1. Contribution profit.
2. Customer fulfillment.
3. Wholesale partner coverage.

Each criterion is normalized to a 0–1 scale. Scenario-specific weights are then applied to calculate a strategic score.

The agent does not simply select the highest-profit solution. Instead, it considers the business context before selecting a recommendation.

- **Profit score:** Rewards higher contribution profit.
- **Service score:** Rewards higher customer fulfillment.
- **Wholesale equity score:** Rewards stronger wholesale partner availability.

### Scenario Testing

The agent was tested under four business scenarios:

| Scenario | Recommended Solution | Profit | Fulfillment |
| -------- | -------------------: | -----: | ----------: |
| Normal Operations | 79 | $45,941 | 66.74% |
| Budget Cut | 2 | $52,916 | 66.36% |
| Race-Season Demand Surge | 79 | $45,941 | 66.74% |
| Competitive Wholesale Pressure | 79 | $45,941 | 66.74% |

Under normal operations, Scenario 79 is recommended because it satisfies the stricter 66.5% fulfillment requirement.

Under the budget-cut scenario, the minimum fulfillment requirement is reduced to 63% and profit receives greater weight. Scenario 2 becomes feasible and is recommended because it generates the highest contribution profit.

During a race-season demand surge, the agent prioritizes customer fulfillment and recommends Scenario 79.

Under competitive wholesale pressure, the agent gives greater weight to wholesale partner coverage and recommends Scenario 79 because it allocates 497 shoes to wholesale while maintaining the required service and budget conditions.

The scenario recommendation visualization is saved at:

```text
images/scenario_recommendations.png
```

### What-If Analysis

| What-If Condition | Recommended Solution |
| ----------------- | -------------------: |
| Higher Service Priority | 79 |
| Higher Profit Priority | 79 |
| Reduced Budget | 79 |

The executed what-if analysis returns Scenario 79 in all three cases. This occurs because the what-if cases inherit the normal-operations minimum fulfillment requirement of 66.5%, which eliminates Scenario 2 before strategic weights are applied. The budget-cut business scenario is different: it explicitly lowers the service threshold to 63%, allowing Scenario 2 to become feasible and profit-focused.

### Final Recommendation

The final recommendation uses the normal-operations scenario.

The agent recommends **Scenario 79** because it is the feasible Pareto solution that satisfies the stricter fulfillment requirement while providing strong customer availability.

#### Recommended Allocation

| Channel | Allocation |
| -------- | ---------: |
| Nike Direct | 293 shoes |
| Nike Retail | 410 shoes |
| Wholesale | 497 shoes |
| Total | 1,200 shoes |

#### Expected Outcomes

| Metric | Result |
| -------- | -----: |
| Contribution Profit | $45,941 |
| Fulfillment Rate | 66.74% |
| Distribution Cost | $3,908 |

Scenario 79 passes all required business constraints:

- Inventory limit: Passed.
- Channel capacity: Passed.
- Distribution budget: Passed.
- Minimum fulfillment: Passed.
- Product compliance: Passed.

The recommendation accepts lower profit than Scenario 2 in exchange for higher fulfillment and stronger allocation to retail and wholesale channels.

The full recommendation is saved in:

```text
FINAL_RECOMMENDATION.txt
```

The executive summary visualization is saved in:

```text
images/final_executive_summary.png
```

### Phase 2 Architecture

The Phase 2 decision-support system uses three stages:

1. **Pareto identification:** Finds mathematically efficient solutions based on profit and fulfillment.
2. **Constraint filtering:** Removes solutions that violate inventory, capacity, budget, fulfillment, or compliance requirements.
3. **Heuristic selection:** Ranks the remaining feasible solutions according to scenario-specific priorities.

The architecture diagram is saved at:

```text
images/phase2_agent_architecture.png
```

### Research Basis for Numerical Thresholds

The numerical thresholds are transparent modeling assumptions calibrated to the 1,200-unit synthetic launch scenario. They are not claims about Nike's confidential operating data.

| Threshold | Model Value | Rationale |
| --------- | ----------: | --------- |
| Total inventory | 1,200 units | Fixed by the synthetic production-run design. |
| Nike Direct capacity | 650 units | Limits channel concentration and represents a modeled direct-channel capacity. |
| Nike Retail capacity | 450 units | Represents a modeled store-channel capacity during the planning period. |
| Wholesale capacity | 500 units | Represents modeled partner capacity and preserves wholesale coverage. |
| Baseline distribution budget | $5,500 | Conservative planning cap above the modeled handling-cost range; stress-tested at $4,500 and $4,700. |
| Minimum fulfillment | 66.5% | Set between the two Phase 1 frontier outcomes, 66.36% and 66.74%, so the filter demonstrates a meaningful service tradeoff. |

The public sources establish the business context for these assumptions. Nike's 2025 Form 10-K documents Nike Direct and wholesale channels and warns that excess inventory can lead to write-downs and discounted sales. The Nike Alphafly product page supports treating size-level availability as a relevant service concern. World Athletics competition rules support treating product compliance as a hard gate. The sources do not publish the synthetic thresholds used in this educational model.

## Visualizations

### Phase 1 Visualizations

- Three-panel optimization visualization.
- Pareto frontier and objective tradeoff analysis.
- Channel allocation comparisons.

Primary Phase 1 visualization:

```text
images/nike_optimization_visualizations.png
```

### Phase 2 Visualizations

- Constraint filtering visualization.
- Scenario recommendation comparison.
- Agent architecture diagram.
- Final executive summary.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- GitHub

## How to Run

1. Clone this repository.
2. Open the project in Visual Studio Code.
3. Install the required Python libraries:

```bash
pip install -r requirements.txt
```

4. Open `optimization_engine.ipynb`.
5. Restart the notebook kernel.
6. Run every cell from beginning to end.
7. Confirm that the final verification cell passes.

## Repository Structure

```text
final_project/
│
├── data/
│   ├── nike_inventory_data.csv
│   └── SOURCE_DOCUMENTATION.md
│
├── images/
│   ├── nike_optimization_visualizations.png
│   ├── phase2_constraint_filtering.png
│   ├── scenario_recommendations.png
│   ├── phase2_agent_architecture.png
│   └── final_executive_summary.png
│
├── optimization_engine.ipynb
├── FINAL_RECOMMENDATION.txt
├── README.md
└── requirements.txt
```

## Limitations

The project uses synthetic data and evaluates 100 generated allocation scenarios. The results are intended to demonstrate multi-objective optimization and explainable decision-support concepts.

The Phase 2 thresholds for channel capacity, distribution budget, and minimum fulfillment are modeling assumptions. They should be replaced with validated operational data before the model is used for an actual business decision.

The model does not include live inventory systems, real-time demand updates, supplier lead times, pricing changes, or a full regulatory review.

The decision agent uses transparent heuristics rather than machine learning. Actual deployment would require validated demand forecasts, current inventory data, approved operating constraints, and human review.

## Conclusion

Phase 1 identifies mathematically efficient tradeoffs between contribution profit and customer fulfillment. Phase 2 adds the operational logic needed to determine which solutions are actually feasible for the business.

The final normal-operations recommendation is Scenario 79 because it satisfies all business requirements and achieves a 66.74% fulfillment rate while allocating the full 1,200-shoe inventory across Nike Direct, Nike retail, and wholesale channels.
