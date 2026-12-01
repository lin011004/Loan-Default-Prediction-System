# Loan Default Prediction System

Educational binary classification of historical credit-contract compliance using South German Credit (UCI). The executed notebook records 1,000 observations and a stratified 800/200 split. Class 1 denotes bad credit.

## Results
Random Forest selected by tuned five-fold training CV ROC-AUC (0.7946). Held-out accuracy 72%, precision 0.5270, recall 0.6500, F1 0.5821, ROC-AUC 0.7717 and average precision 0.6448.

## Files
- `Loan_Default_Prediction.ipynb`: executed notebook with code and original results.
- `Loan_Default_Executed_Notebook.html`: offline-readable notebook export.
- `Loan_Default_Project_Report.pdf`: full report with all 11 original figures.
- `Loan_Default_One_Page_Summary.pdf`: submission summary.
- `Loan_Default_Presentation.pptx`: editable 14-slide deck.
- `Loan_Default_Presentation.pdf`: slide preview.
- `requirements.txt`: Python dependencies.

## Reproduce
Open the notebook in Google Colab or Jupyter and run all cells. It loads a local `loan_data.csv` if available or downloads the original UCI archive, performs preprocessing and training, and generates output files. Internet access is required for first-time download. Dataset and trained model binaries are not included in this package; the notebook generates them when run. Dataset reference in notebook: https://doi.org/10.24432/C5X89F.

## Limitations
Historical oversampled data are not representative of current default rates. Scores are not calibrated probabilities. Independent validation and fairness assessment are needed. This project is not intended for automated lending decisions.
