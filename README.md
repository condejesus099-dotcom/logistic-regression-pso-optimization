# Logistic Regression Optimization: PSO vs. Orange Data Mining

Comparative study evaluating **Particle Swarm Optimization (PSO)** implemented in Python against **Logistic Regression** in **Orange Data Mining** for binary classification of sleep disorders using the *Sleep Health and Lifestyle Dataset*.

Developed as part of the **Optimization and Simulation Algorithms** coursework in the *B.S. in Data Science (Ingeniería en Ciencia de Datos)* program at **Universidad Veracruzana**.

---

## Project Objective

Analyze and compare the optimization behavior, parameter convergence, and generalization performance of a metaheuristic swarm-based approach (PSO) versus a classical regularized optimization workflow (Orange Data Mining) when predicting sleep disorder presence from standardized health indicators (**Sleep Duration** and **Age**).

---

## Repository Structure

* `README.md` — Project overview, methodology, and comparative results.
* `Sleep_health_and_lifestyle_dataset.csv` — Raw dataset containing sleep, biometric, and lifestyle variables.
* `train_std.csv` & `test_std.csv` — Standardized training and testing splits used for model fitting and out-of-sample evaluation.
* `ajuste_regresion_logistica_pso_colab.ipynb` — Python implementation of the PSO algorithm to optimize logistic regression coefficients ($\beta_0, \beta_1, \beta_2$) by minimizing Mean Squared Error (MSE).
* `flujo.ows` — Orange Data Mining visual workflow (`File` → `Logistic Regression` → `Data Table`) used as the regularized baseline model.
* `proyecto-algoritmos.pdf` — Full technical report detailing mathematical formulation, parameter bounds, convergence analysis, and conclusions.

---

## Methodology

1. **Data Preprocessing:** Standardization of predictor variables (`Sleep Duration` and `Age`) and stratified partitioning into training (`train_std.csv`) and test (`test_std.csv`) sets.
2. **PSO Parameter Optimization (Python):** Custom swarm optimization updating particle velocities and positions across bounded search intervals to minimize training MSE without explicit regularization.
3. **Baseline Modeling (Orange Data Mining):** Visual pipeline fitting L2-regularized logistic regression on the standardized training split and evaluating predictions on `test_std.csv`.

---

## Key Results & Takeaways

| Approach | Environment | Train MSE | Test MSE | Behavior |
| :--- | :--- | :---: | :---: | :--- |
| **Particle Swarm Optimization (PSO)** | Python / Google Colab | **0.0931** | 0.1545 | Fast error minimization; slight overfitting without regularization ($\beta_2$ reached the `15.0` upper bound) |
| **Logistic Regression (Baseline)** | Orange Data Mining | **0.102312** | **0.1286** | Stronger out-of-sample generalization due to built-in regularization |

* **Generalization vs. Fit:** While PSO achieved a low training MSE (`0.0931`), the absence of a regularization penalty allowed parameter drift toward search boundaries, resulting in a slightly higher test MSE (`0.1545`) compared to Orange Data Mining (`0.1286`).
* **Domain Interpretability:** Both optimization methods converged on consistent physiological relationships: **longer sleep duration decreases** the probability of a sleep disorder, whereas **higher age increases** risk.

---

## Tech Stack

* **Languages & Libraries:** Python (`NumPy`, `Pandas`, `Matplotlib`)
* **Tools & Platforms:** Google Colab, Orange Data Mining, Git & GitHub
