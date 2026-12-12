# Customer Churn Prediction and Survival Analysis

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/) [![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-orange?logo=jupyter&logoColor=white)](https://jupyter.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A customer-retention analytics project combining churn classification with survival analysis. The notebooks use customer account, service, billing, and tenure information to explore churn risk and customer retention over time.

## Project contents

<details open>
<summary>Explore the data and notebooks</summary>

| File | Description |
| --- | --- |
| [`Customer_Churn_Prediction_using_ANN (1).ipynb`](Customer_Churn_Prediction_using_ANN%20(1).ipynb) | Churn prediction workflow. The original project describes class balancing, Random Forest, hyperparameter tuning, and an Artificial Neural Network. |
| [`Survival Analysis.ipynb`](Survival%20Analysis.ipynb) | Survival analysis of customer churn. |
| [`WA_Fn-UseC_-Telco-Customer-Churn.csv`](WA_Fn-UseC_-Telco-Customer-Churn.csv) | Customer churn dataset used by the notebooks. |

</details>

## Getting started

1. Clone the repository and open it in JupyterLab or Jupyter Notebook.
2. Keep the CSV file in the repository root, then open the notebook you want to run.
3. Execute cells in order and install the Python packages imported by the notebook as needed.

```bash
python -m venv .venv
# Activate the environment, then install Jupyter and notebook-specific packages.
python -m pip install jupyter
jupyter lab
```

Churn scores and survival estimates are analytical outputs, not guarantees about individual customer behavior. Use them responsibly and consider privacy, fairness, and appropriate validation before any operational use.

## License

Project code is available under the [MIT License](LICENSE). Dataset rights and terms are separate from the code license.
