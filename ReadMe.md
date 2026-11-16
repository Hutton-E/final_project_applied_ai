# Nike Competitive-Running Inventory Allocation Optimization

## Project Overview

This project develops a multi-objective optimization decision model for allocating a limited supply of premium competitive-running shoes across Nike Direct, Nike retail stores, and wholesale running retailers.

The model evaluates two competing business objectives:

1. Maximize expected contribution profit.
2. Maximize customer service quality, measured by the percentage of forecast demand fulfilled.

The purpose is to identify efficient inventory allocation strategies and demonstrate the tradeoffs between profitability and customer fulfillment.

## Business Problem

Nike must decide how to distribute limited inventory across different sales channels and shoe sizes.

Allocating more inventory to higher-margin channels can improve profitability, but it may reduce product availability in other channels. Allocating additional inventory to improve availability can also create leftover inventory and markdown costs.

The optimization model evaluates these competing priorities to help identify effective allocation strategies.

## Objectives

- **Objective 1:** Maximize contribution profit.
- **Objective 2:** Maximize customer service quality, measured as the average fulfillment rate across Nike Direct, Nike retail, and wholesale channels. Each channel's fulfillment rate is calculated using fulfilled demand divided by forecast demand for that channel.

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

The dataset is illustrative and does not represent confidential Nike business information.

Dataset location: `data/nike_inventory_data.csv`

## Methodology

The project follows these steps:

1. Generate synthetic inventory allocation scenarios.
2. Validate and explore the dataset.
3. Calculate contribution profit and customer fulfillment.
4. Identify Pareto-optimal and dominated solutions.
5. Analyze dominated solutions.
6. Identify five strategic solutions.
7. Visualize the tradeoffs between business objectives.
8. Interpret the results from a business perspective.

## Strategic Solutions

The model evaluates five approaches:

- Balanced Strategy
- Equity Strategy
- Profit Priority Strategy
- Customer Service Priority Strategy
- Custom Weighted Strategy (70% profit / 30% fulfillment)

These strategies demonstrate how different business priorities can influence inventory allocation decisions.

## Visualizations

The project includes a three-panel visualization showing:

1. Inventory allocation decisions.
2. The Pareto frontier and objective tradeoffs.
3. The relationship between Nike Direct allocation, profit, and fulfillment.

Visualization location: `images/nike_optimization_visualizations.png`

## Repository Structure

```text
final_project_applied_ai/
│
├── data/
│   └── nike_inventory_data.csv
│
├── images/
│   └── nike_optimization_visualizations.png
│
├── optimization_engine.ipynb
│
└── README.md
```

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
3. Install the required Python libraries.
4. Open `optimization_engine.ipynb`.
5. Run the notebook cells from beginning to end.

## Limitations

The project uses synthetic data and evaluates 100 generated allocation scenarios. The results are intended to demonstrate multi-objective optimization concepts and should not be interpreted as actual Nike business results.

## Results and Findings

The final model evaluated 100 inventory allocation scenarios and identified two Pareto-optimal solutions.

### Pareto-Optimal Results

| Scenario | Contribution Profit | Fulfillment Rate |
| -------- | ------------------: | ---------------: |
| 2        |          $52,916.00 |           66.36% |
| 79       |          $45,941.00 |           66.74% |

Scenario 2 provides the highest contribution profit, while Scenario 79 achieves the highest customer fulfillment rate.

Scenario 79 improves fulfillment by approximately 0.38 percentage points compared with Scenario 2, while Scenario 2 generates $6,975 more contribution profit.

### Strategic Allocation Comparison

| Strategy                  | Scenario | Nike Direct | Nike Retail | Wholesale |
| ------------------------- | -------: | ----------: | ----------: | --------: |
| Balanced                  |        2 |         606 |         260 |       334 |
| Equity                    |        2 |         606 |         260 |       334 |
| Profit Priority           |        2 |         606 |         260 |       334 |
| Customer Service Priority |       79 |         293 |         410 |       497 |
| Custom Weighted (70/30)   |        2 |         606 |         260 |       334 |

Each strategy allocates the full inventory supply of 1,200 shoes.

### Business Interpretation

The results demonstrate that inventory allocation involves competing business priorities.

Scenario 2 is the strongest choice when profitability is the primary concern. Scenario 79 provides a slightly higher fulfillment rate and distributes more inventory through retail and wholesale channels.

The model demonstrates how multi-objective optimization can help decision-makers compare alternative allocation strategies rather than relying on a single performance measure.

## Conclusion

This project demonstrates how multi-objective optimization can help businesses evaluate competing goals, understand tradeoffs, and make more informed inventory allocation decisions.
