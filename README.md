# Data Science and Generative AI (IB2AD0), 2026-27

Coursework notebooks, one per topic. Each runs from top to bottom and explains its results after the code.

| Week | Notebook | What it shows |
|---|---|---|
| 2 | [Data engineering](Week02_Data_Engineering.ipynb) | Joins that lose rows, sheets with mismatched column names, mean against median |
| 3 | [Titanic EDA](Titanic_EDA.ipynb) | Port of boarding looks important but mostly reflects class |
| 4 | [Decision trees](Week04_Decision_Trees.ipynb) | Why 88% accuracy can be worse than guessing; tuning a tree |
| 4 | [Regression and recall](Week04_Regression_and_Recall.ipynb) | Lasso, and choosing a metric when a missed cancer costs more than a false alarm |
| 5 | [Hackathon and ensembles](Week05_Hackathon_and_Ensembles.ipynb) | A survey too small to support a useful model; forest against boosting |
| 6 | [Neural networks](Week06_Neural_Networks.ipynb) | Training time matters more than architecture here; handling rare cases |
| 7 | [Loan classification](Week07_Loan_Classification.ipynb) | Four models and a baseline compared, and a label that may not mean what it seems to |
| 7 | [CNN on chest X-rays](Week07_CNN_Chest_Xray.ipynb) | 97.5% on validation, 85.6% on test |
| 8 | [BERT sentiment](Week08_BERT_Sentiment.ipynb) | A pretrained transformer against simple word counts |

## Data
`fake_sales.xlsx`, `titanic.csv`, `students_two.csv`, `credit_data_final.csv` and `loan_data.csv` are module files from my.wbs and are not republished here. Put them next to the notebook to run it. `pneumoniamnist.npz` comes from [MedMNIST](https://medmnist.com/). The house prices, tumour, diabetes and film review data load by themselves.

## Use of AI
The Titanic notebook was uploaded in October. The other notebooks were completed or tidied up after teaching ended, in December 2026. Claude (Anthropic) was used to write code and first drafts of the notes.
