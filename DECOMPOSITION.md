# DECOMPOSITION — the task in named parts, before any code

## 1. The subproblems

The main objective is to identify a suitable inventory ordering policy by comparing three computational approaches under identical evaluation conditions. I divide the task into seven subproblems.

| Subproblem | Responsibility |
|---|---|
| S1. Environment configuration | Define the shop, inventory states, legal ordering actions, demand distribution, costs and discount factor. |
| S2. Order-up-to sweep | Evaluate candidate inventory targets through simulation and select the best-performing order-up-to policy. |
| S3. Value iteration | Use the transition probabilities and expected rewards to calculate an optimal ordering policy through Bellman backups. |
| S4. Q-learning | Learn an ordering policy from sampled experience using epsilon-greedy action selection and Q-value updates. |
| S5. Common policy evaluation | Evaluate the policies using the same exact discounted-return scoring function and compare their regret, variability and computational costs. |
| S6. Sensitivity and budget analysis | Change the fixed delivery fee and investigate how the comparison depends on the available number of simulated days. |
| S7. Recommendation and reporting | Interpret the experimental results, recommend an appropriate strategy and document its advantages, limitations and assumptions. |

Each subproblem has a distinct responsibility. S1 defines the environment, S2–S4 generate policies, S5 evaluates them, S6 examines sensitivity, and S7 interprets the evidence.

The decomposition covers all requirements without duplicating the implementation of the scoring function. The three policy-generation methods remain separate because they require different types of information and use different computational principles.

## 2. Inputs, outputs and data flow

Let N represent the number of inventory states and A represent the number of possible ordering actions.

| Subproblem | Inputs | Outputs |
|---|---|---|
| S1 | Shop parameters, demand probabilities, inventory capacity, delivery fee K, discount factor gamma | Environment configuration, legal action mask of shape (N, A), simulator, transition table of shape (A, N, N), reward matrix of shape (N, A) |
| S2 | Simulator, candidate stock targets, simulation budget, random seed, discount factor | Selected stock target S, policy array of shape (N,), computational cost |
| S3 | Transition table, reward matrix, legal action mask, discount factor, convergence tolerance | Value vector of shape (N,), action-value matrix of shape (N, A), optimal policy array of shape (N,), backup count |
| S4 | Simulator, legal action mask, random seed, learning rate, epsilon, discount factor, training budget | Learned Q-table of shape (N, A), greedy policy array of shape (N,), number of sampled days |
| S5 | Policies from S2–S4, common scoring function, optimal benchmark, execution measurements | Discounted returns, regrets, summary statistics and computational costs |
| S6 | Original environment configuration, alternative delivery fee, common seeds and different simulation budgets | Comparative results across delivery conditions and experience budgets |
| S7 | Baseline results, sensitivity results and algorithm characteristics | JUSTIFICATION.md and final recommendation |

### Data flow

```text
S1: Environment configuration
          |
          +--> S2: Order-up-to sweep --+
          |                            |
          +--> S3: Value iteration ----+--> S5: Common evaluation
          |                            |            |
          +--> S4: Q-learning ---------+            |
                                                    v
                                      S6: Sensitivity and budget analysis
                                                    |
                                                    v
                                      S7: Recommendation and reporting
```

The environment provides a common definition of states, actions and rewards. Each strategy receives only the information permitted by its approach and independently produces a policy.

The policies are then passed to the same evaluation function. The optimal policy provides a benchmark for measuring regret. After the baseline comparison, the delivery fee is changed and the relevant experiments are repeated. The final recommendation uses both the baseline and sensitivity results.

### Input validation and failure handling

- S1: Demand probabilities must form a valid probability distribution, inventory capacity must be positive, and the discount factor must be between zero and one.
- S2: Candidate inventory targets must be feasible, and the simulation budget must be sufficient to evaluate them.
- S3: Transition probabilities, reward dimensions and legal action masks must be consistent. If value iteration fails to converge within the supplied limit, its result should not be presented as a verified optimum.
- S4: Exploration and learning parameters must be valid. Action selection must exclude illegal orders, and Q-value updates must use only legal next-state actions.
- S5: Every policy must contain a valid action for every inventory state. Invalid policies must not be included in the comparison.
- S6: Only the intended experimental condition should change. Other parameters must remain consistent so that differences can be interpreted correctly.
- S7: Missing results or failed checks must be reported rather than replaced with unsupported estimates.

These interfaces allow each policy-generation method to be implemented and tested independently.

## 3. Constraints, assumptions and the reason for the split

### Constraints

The order-up-to sweep must rely on simulated experience when selecting its inventory target. Its search is restricted to the order-up-to family of policies.

Value iteration requires access to the transition probabilities and expected rewards. Its Bellman backups must respect the legal action mask.

Q-learning must learn from sampled transitions rather than directly accessing the transition probability table. Its action selection must balance exploration and exploitation.

All three methods must be evaluated using the same shop configuration, starting inventory, discount factor of 0.95 and exact expected discounted-return scoring rule.

The stochastic methods must use the same ten random seeds for the main comparison. Computational costs must distinguish sampled environment days, backups and execution time.

During sensitivity analysis, the delivery fee must change while the remaining shop parameters stay constant. The budget comparison must account for the actual number of simulated days used by each sample-based method.

### Assumptions

The following assumptions support the decomposition:

- The shop can be represented as a finite Markov decision process.
- The current inventory state contains sufficient information for making ordering decisions.
- Demand probabilities and shop parameters remain stationary within each experimental scenario.
- The simulator accurately represents the supplied transition and reward model.
- The shop is a continuing process rather than a problem with a natural terminal state.
- The available random seeds provide useful, although limited, evidence about the variability of stochastic methods.
- Exact policy evaluation provides a consistent benchmark independently of the randomness used during training.

The most important assumption is that the simulator and the transition model represent the same underlying environment. If this assumption fails, the three methods may effectively solve different problems, making their scores and regret values misleading.

### Alternative decomposition considered

An alternative was to divide the assignment into three independent pipelines, one for each strategy, with each pipeline responsible for policy generation, evaluation and reporting.

I rejected this approach because it would duplicate the evaluation logic and increase the risk of inconsistent scoring conditions. It would also make it harder to determine whether performance differences result from the algorithms themselves or from differences in their evaluation procedures.

The selected decomposition separates policy generation from policy evaluation. This makes the comparison more transparent, reduces unnecessary duplication and allows implementation errors to be isolated more easily.

Keeping sensitivity analysis separate also makes it possible to investigate the effects of delivery costs and experience budgets without changing the underlying algorithm implementations.

Overall, this decomposition provides a clear path from environment definition to policy generation, controlled evaluation and an evidence-based recommendation.
