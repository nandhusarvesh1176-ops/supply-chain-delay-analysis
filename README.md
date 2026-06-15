# Supply Chain Delay Analysis
## Identifying Key Drivers of Delivery Delays in E-Commerce Logistics

### Project Overview
Analysed 11,000+ shipment records from an e-commerce company to identify 
root causes of delivery delays and deliver actionable recommendations 
to improve last-mile logistics performance.

### Business Problem
40% of all shipments are delayed — impacting customer satisfaction and 
retention. This analysis investigates why.

### Tools Used
- Python (pandas, matplotlib, seaborn)
- Google Colab
- Excel

### Key Findings
1. **Discount Priority Bias** — High-discount orders are 3x more likely 
   to arrive on time, suggesting full-price customers are deprioritised
2. **Weight Threshold Risk** — Delayed orders are ~900 gms heavier on average; 
   packages above 4,000 gms are high delay risk
3. **Systemic Problem** — No single warehouse or shipment mode is responsible; 
   the issue is pipeline-wide

### Recommendations
1. Implement fulfilment priority based on order value, not discount level
2. Flag orders above 4,000 gms as high delay risk at order placement
3. Conduct end-to-end process audit across the fulfilment pipeline

### Files in this Repository
- `Supply_Chain_Delay_Analysis.ipynb` — Full analysis notebook
- `Train.csv` — Dataset (source: Kaggle)
- `charts/` — All visualisation outputs
