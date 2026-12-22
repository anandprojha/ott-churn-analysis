# Churn Analysis and Customer Intelligence

## The Business Challenge
In the hyper-competitive OTT landscape (Netflix, Hotstar, Prime), retention is the only way to survive. Acting as a Data Analyst, I identify high-risk subscribers using a multi-dimensional dataset (customer demographics, subscription tiers and support escalations).

## Tools
Python (pandas, NumPy, Matplotlib, Seaborn), Jupyter

## Key findings (21 customers)
- Churn rate 28.6%; 18.7% of monthly revenue lost
- Monthly contracts: 55.6% churn; annual: 8.3%
- Basic plan: 60% churn and 53% of lost monthly revenue
- Referral customers: 5 of 6 churned
- All 5 customers with an escalated complaint churned

![Churn by plan](images/churn_by_plan.png)
![Churn by contract](images/churn_by_contract.png)
![Churn by acquisition](images/churn_by_acquisition.png)

## Recommendations
Offer monthly users an annual plan, review Basic pricing and the referral offer, follow up escalations quickly, and contact active medium-risk customers.

## Limitations
Very small sample, so findings are not proven causes. The source of churn_score is unknown, and one unusually high monthly charge (92.99) needs verification.

## Run it
```
pip install -r requirements.txt
jupyter notebook churn_analysis.ipynb
```
