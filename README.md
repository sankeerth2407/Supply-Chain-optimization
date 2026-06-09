# Supply-Chain-optimization

# Supply Chain Network Optimization

> Minimizing transportation costs across a U.S. regional distribution 
> network using Linear Programming, Greedy Heuristics, and 
> Gradient-Based Optimization.

## Overview
This project applies three optimization techniques to a real-world 
supply chain problem — allocating shipments from 5 warehouses to 
7 customer regions at minimum cost, using actual U.S. government data.

**Optimal Monthly Cost: $7,282** (all three models converged)

## Data Sources
- [U.S. Census Bureau CBP 2022](https://data.census.gov/table) — demand estimation
- [BTS Freight Analysis Framework FAF5](https://www.bts.gov/topics/freight-transportation) — transportation costs

## Methods
| Model | Cost | Optimality |
|---|---|---|
| Linear Programming (PuLP) | $7,282 | Global Optimal |
| Greedy Heuristic | $7,282 | Near-Optimal |
| Gradient-Based SLSQP | $7,282 | Local Optimal |

## Key Results
- All 3 models converged to the same optimal cost
- Network operates at ~33.5% capacity — room for growth
- Cost scales linearly with demand (no structural breaks at 70–130%)

## Visualizations
![Model Comparison](outputs/model_comparison.png)
![Network Diagram](outputs/network_diagram.png)
![Sensitivity Analysis](outputs/sensitivity_analysis.png)
![Warehouse Utilization](outputs/warehouse_utilization.png)

## How to Run
```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/supply-chain-optimization.git
cd supply-chain-optimization

# 2. Create environment
conda create -n supply_chain_opt python=3.10
conda activate supply_chain_opt
pip install -r requirements.txt

# 3. Add data files to data/raw/
# Download census_cbp.csv from data.census.gov
# Download bts_faf5.csv from bts.gov/topics/freight-transportation

# 4. Launch notebook
jupyter notebook notebooks/supply_chain_optimization.ipynb
```

## Report
Full analysis report available in `outputs/supply_chain_report_black.docx`

## Tools & Libraries
Python · PuLP · SciPy · NetworkX · Matplotlib · Pandas · NumPy
