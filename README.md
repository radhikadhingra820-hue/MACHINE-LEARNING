# MACHINE LEARNING

A practical collection of machine-learning notebooks documenting hands-on learning, mathematical foundations, implementations from scratch, exploratory analysis, and model evaluation using Python.

## Main learning notebooks

### 1. [House Price Prediction — Linear Regression](Housing_Linear_Regression.ipynb)

A from-scratch implementation of simple and multiple linear regression on a housing dataset, with a Scikit-learn benchmark.

Topics include:
- Exploratory data analysis and preparing numerical/categorical features.
- Linear regression hypothesis, cost function, and gradient calculations.
- Gradient descent and cost convergence.
- Feature scaling and avoiding test-data leakage.
- Simple and multiple linear regression implemented with NumPy.
- Evaluation using MAE, MSE, RMSE, and R².
- Comparison with Scikit-learn and model diagnostics.

### 2. [Regression, Optimization & Regularization](ML_Regression_Optimization_and_Regularization.ipynb)

A step-by-step notebook focused on understanding and implementing optimization and regularization concepts from scratch.

Topics include:
- Batch, stochastic, and mini-batch gradient descent.
- Learning-rate and batch-size experiments.
- Ridge (L2) and Lasso (L1) regression: cost functions, gradients, and training.
- Multi-feature regression using vectorized NumPy operations.
- Standardization using training-set statistics.
- Training, validation, and test splits.
- Hyperparameter selection using validation MSE.
- Elastic Net: combining L1 and L2 penalties, implementing its cost and gradients, training, and tuning both coefficients.
- Final evaluation on a held-out test set.

## Earlier exploratory notebooks

- [Zomato dataset EDA](Untitled6.ipynb) — data inspection, missing-value exploration, country/rating analysis, and visualizations.
- [Purchase dataset analysis and preprocessing](Untitled7.ipynb) — feature encoding, handling missing values, exploratory plots, and preparation of features and target for modeling.

## Tools and environment

The notebooks use Python and common data-science libraries such as:
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn (for model benchmarking and selected preprocessing/evaluation tasks)

They are designed for Google Colab or Jupyter Notebook. Each notebook lists its own data-file requirements and setup steps near the beginning; upload the required dataset files before running those notebooks.

## Learning approach

The repository emphasizes understanding the mathematics behind each algorithm, implementing core pieces independently, testing them on small examples, and then evaluating behavior on datasets. Results are interpreted using appropriate training, validation, and test data rather than relying only on training performance.
