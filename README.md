# Market Basket Analysis using Apriori Algorithm

## Project Overview

This project implements Market Basket Analysis using the Apriori algorithm to identify frequently purchased products and discover associations between items in retail transactions.

The project uses the Online Retail dataset and applies association rule mining to uncover purchasing patterns.

## Objectives

- Identify frequently purchased products.
- Discover frequent itemsets.
- Generate association rules.
- Analyse product relationships using Support, Confidence and Lift.
- Visualize purchasing patterns.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Mlxtend

## Project Workflow

1. Data loading and preprocessing.
2. Exploratory Data Analysis.
3. Transaction basket matrix creation.
4. Frequent itemset mining using Apriori.
5. Association rule generation.
6. Rule filtering using confidence and lift.
7. Data visualization and result export.

## Algorithm

**Apriori Algorithm**

Apriori identifies frequent itemsets using the downward-closure property. It eliminates item combinations that cannot satisfy the minimum support threshold.

## Evaluation Metrics

- **Support:** Frequency of an itemset in all transactions.
- **Confidence:** Likelihood of purchasing the consequent when the antecedent is purchased.
- **Lift:** Strength of association between two itemsets relative to their independent occurrence.

## Project Configuration

- Minimum Support: 0.02
- Minimum Confidence: 0.30
- Maximum Itemset Length: 3
- Analysis Country: United Kingdom

## How to Run

1. Clone the repository.
2. Install the required dependencies.
3. Open the Jupyter Notebook.
4. Run the notebook cells sequentially.

```bash
pip install -r requirements.txt
jupyter notebook
```

## Applications

- Product recommendation
- Cross-selling
- Retail inventory planning
- Product placement optimization

## Limitations

- Analysis is restricted to UK transactions.
- Only the top 100 products are considered.
- Itemsets are limited to a maximum length of three.
- Association does not imply causation.

## Author

Shafeeh Bin Shakkir
