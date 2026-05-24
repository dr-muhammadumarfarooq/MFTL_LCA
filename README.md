# MFTLLCA
Accelerating Life Cycle Inventory Development through Correlation-Aware Multi-Fidelity Transfer Learning: Case Studies in Cradle-to-Gate Manufacturing Energy Modeling

Details can be requested via email: muf@umich.edu


### Implementation and hyperparameter configuration details

| Item | Implementation detail |
| :--- | :--- |
| **Input scaling** | Inputs normalized to [0, 1] |
| **Target scaling** | Absolute-maximum scaling |
| **ANN architecture** | Input layer, one hidden layer, output layer |
| **Hidden neurons tested** | $H \in \{4, 8, 12\}$ |
| **Learning rates tested** | $\{0.001, 0.01, 0.1\}$ |
| **$\lambda$ values tested** | $\{0.1, 0.3, 0.5, 0.7, 1.0\}$ |
| **Optimizer** | Adam |
| **Selection metric** | Minimum validation RMSE; validation $R^2$ as secondary check |
| **$\lambda$ during boosting** | Fixed after grid search |
| **Adaptive variable** | Sample-weight distribution |
| **Boosting update error** | Pointwise scaled squared residual |
| **Maximum boosting rounds** | 30 |
| **Stopping criterion** | Loss below $1 \times 10^{-6}$ or maximum epoch/boosting limit |
| **Rolling selected setup** | $\lambda = 0.5$, 12 hidden neurons, learning rate = 0.01 |
| **Material-extrusion selected setup** | $\lambda = 0.1$, 12 hidden neurons, learning rate = 0.01 |
| **Evaluation metrics** | $R^2$, RMSE, MAE, MedAE |
