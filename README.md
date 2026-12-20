# Repeat Purchase Prediction

Which customers of an online retailer will order again in the next 90 days, and who should get a discount?

## What I found
- A simple model using three features (recency, frequency, spend) ranks customers well. In the test period, 82.6% of customers in the top score group bought again, against 11.9% in the bottom group.
- Recency alone does most of the work. Ranking by days since last order gives a ROC AUC of 0.762, and the logistic regression improves this modestly to 0.793.
- The random forest scored about the same (0.791), so I kept the simpler logistic regression.
- A high score does not mean a discount will work. The top group may buy anyway, so I suggest a small test on the middle groups.

![Repeat rate by score group](reports/figures/score_groups.png)

| Model | Precision | Recall | ROC AUC |
|---|---|---|---|
| Baseline rule (ordered in last 90 days) | 0.68 | 0.59 | 0.762 |
| Logistic regression | 0.77 | 0.47 | 0.793 |
| Random forest | 0.80 | 0.44 | 0.791 |

## Approach
1. **Clean** the data: removed rows with no customer ID, cancellations, zero or negative quantity or price, and duplicates (1.07M rows down to 779K, covering 5,878 customers).
2. **Build features** for each customer from orders before a cut-off date: recency, frequency and total spend.
3. **Label** each customer by whether they ordered in the next 90 days.
4. **Split by time:** train on 1 June 2011 and test on 1 September 2011, so the test period is later than the training period.
5. **Compare** a baseline rule, logistic regression and a random forest, then group customers by score and check their real repeat rates.

## Data
[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from the UCI Machine Learning Repository: transactions of a UK online retailer from December 2009 to December 2011. The file is too large to upload here. Download `online_retail_II.xlsx` and place it in a `data/` folder.

## Files
- `notebooks/`: run in order: `01_data_cleaning`, `02_customer_features`, `03_model`, `04_recommendations`
- `reports/`: charts and result tables

## Run it
```bash
pip install -r requirements.txt
```
Then open the notebooks from the `notebooks/` folder and run them in order.

## Limitations
- Many customers are wholesalers, so their buying differs from normal shoppers.
- Repeat buying was higher in the test period (42.7% vs 32.9%), probably because of Christmas shopping, so the scores are not exact probabilities.
- Most customers appear in both the training and test tables, so the test checks a later period, not new customers.
- The model predicts who will buy, not who will respond to a discount.
- It uses only three simple features and one test period.

**Tools:** Python (pandas, scikit-learn, matplotlib)
