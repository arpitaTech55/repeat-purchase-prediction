# Repeat Purchase Prediction

Which customers of an online retailer will order again in the next 90 days, and who should get a discount?

## What I found
[One or two lines. e.g. LightGBM got an AUC of 0.XX against 0.XX for a simple "bought recently" rule. The top 20% of customers by score captured XX% of repeat buyers.]

## What I recommend
[One or two lines. e.g. Send the discount to customers with medium purchase probability and high past spend. Customers who are very likely to return would buy anyway, so a discount just loses margin. Test it with a 10% holdout group first.]

## Data
[Online Retail II (UCI)](https://archive.ics.uci.edu/dataset/502/online+retail+ii): about 1M transactions from a UK gift retailer, Dec 2009 to Dec 2011. Many buyers are wholesalers. Download it into the `data/` folder.

## How I did it
- **Cleaning:** dropped rows with no customer ID, treated cancellations separately, removed bad prices and quantities, and counted one purchase as one invoice.
- **Label:** I picked cutoff dates and used only data before each one to build features. The label is 1 if the customer ordered in the 90 days after. Train, validation and test use different cutoffs so the model never sees the future.
- **Features:** recency, frequency, spend, tenure, gap between orders, recent activity, returns.
- **Models:** a "bought in the last 90 days" rule, logistic regression, and LightGBM.

## Results
| Model | ROC-AUC | Lift @ top 20% |
|---|---|---|
| Recency rule | | |
| Logistic regression | | |
| LightGBM | | |

[Add a lift chart and a SHAP plot here.]

## Limitations
- One retailer, mostly wholesale customers
- No discount or marketing data, so I can't measure whether a discount actually changes behaviour
- Only two years of history

## Run it
```bash
pip install -r requirements.txt
jupyter notebook
```
Run the notebooks in `notebooks/` in order (01 to 04).

[Your name] | [LinkedIn]
