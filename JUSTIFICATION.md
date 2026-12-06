# JUSTIFICATION — which route, and why

## 1. What was held identical

The purpose of this experiment was to compare three approaches to inventory optimisation: order-up-to sweep, value iteration and Q-learning.

The shop environment, transition model, simulation drivers, scoring function and testing functions were supplied in the original notebook. With AI assistance, I implemented the Bellman backup, epsilon-greedy action selection and Q-learning update. I also selected the fixed delivery fee for the second experiment.

Both `check_bellman_backup` and `check_q_learning` passed all supplied tests. These checks verify the correctness of the implemented operations, including expected future values, legal action selection and Q-value updates. However, passing these tests does not guarantee that Q-learning will discover an optimal policy within a limited training budget.

The following conditions were held identical:

- The shop environment and starting inventory.
- The discount factor of 0.95.
- The exact expected discounted-return scoring function.
- The ten random seeds used by the stochastic methods.
- The legal inventory states and ordering actions.
- The delivery fee within each experimental scenario.

These conditions are established in the notebook setup and used in Parts 3 and 4.

The computational budgets were not identical in the main experiments. The sweep used 33,000 simulated days per run, while Q-learning used 100,000 days. Value iteration used no sampled days because it received the transition model directly.

The experience budget comparison in Part 4c examines this difference separately.

## 2. Why each route behaves as it does

### Order-up-to sweep

The principle behind this approach is simulation-based search within a restricted policy family. The algorithm evaluates different inventory targets and selects the target with the best estimated performance.

I expected this approach to perform well when regularly replenishing inventory was economically reasonable. The baseline experiment confirmed this expectation: the sweep achieved a score of 8460.22 tenge and zero regret.

However, when a delivery fee of 200 tenge was introduced, the sweep's regret increased to 983.27 tenge.

The fixed fee creates an incentive to avoid frequent small orders. A conventional order-up-to policy cannot independently choose when to place an order and how much inventory to replenish.

Therefore, additional simulation cannot necessarily overcome the limitations of its policy family.

### Value iteration

Value iteration is based on dynamic programming and the Bellman optimality equation:

V(s) = maxₐ [R(s,a) + γ Σ P(s'|s,a)V(s')]

The algorithm calculates expected rewards and discounted future values for legal actions.

In a finite discounted Markov decision process, the Bellman optimality operator is a contraction. Repeated application of this operator converges toward the optimal value function.

I expected value iteration to provide the optimal benchmark because it has access to the complete transition model.

The experiment confirmed this expectation. It achieved zero regret both without a delivery fee and with a delivery fee of 200 tenge.

However, value iteration requires a reliable transition and reward model. If demand probabilities are unknown or inaccurate, its calculated policy may not represent the best decision in the actual shop.

### Q-learning

Q-learning is a model-free reinforcement learning approach based on temporal-difference learning.

Its update rule is:

Q(s,a) ← Q(s,a) + α[r + γ max Q(s',a') − Q(s,a)]

The algorithm improves its estimates using observed rewards and estimated future action values.

Epsilon-greedy action selection balances exploration of alternative actions with exploitation of the current knowledge.

Unlike value iteration, Q-learning does not need the transition table during training. Unlike the sweep, it is not restricted to a single order-up-to inventory target.

I expected Q-learning to discover more flexible policies when a delivery fee was introduced. The results supported this expectation: its mean regret was 86.17 tenge, compared with 983.27 tenge for the sweep.

However, Q-learning depends on sufficient experience, appropriate exploration and suitable learning-rate parameters. A finite training budget does not guarantee convergence to an optimal policy.

The shop is a continuing process, so the end of a simulated episode is a truncation rather than a terminal state. Future values must therefore remain part of the Q-learning update.

## 3. What was measured

### Experimental settings

All policies were evaluated using the exact expected discounted return from the starting inventory.

The discount factor was 0.95. The stochastic strategies were evaluated using ten seeds, from 0 to 9.

Q-learning used the following parameters:

- Initial learning rate: 0.5.
- Learning-rate half-life parameter: 50.
- Epsilon: 0.2.
- Main training budget: 100,000 simulated days per run.

The learning rate decreased according to the supplied schedule:

alpha / (1 + n / half_life)

These parameters, random seeds and shop configurations allow the experiments to be reproduced from the completed notebook.

### Baseline experiment: no delivery fee

| Strategy | Mean score | Score SD | Minimum score | Maximum score | Mean regret |
|---|---:|---:|---:|---:|---:|
| Order-up-to sweep | 8460.22 | 0.00 | 8460.22 | 8460.22 | 0.00 |
| Value iteration | 8460.22 | 0.00 | 8460.22 | 8460.22 | 0.00 |
| Q-learning | 8421.02 | 41.49 | 8341.48 | 8460.22 | 39.20 |

The sweep and Q-learning were each evaluated over ten seeds. Value iteration was deterministic and required only one run.

The sweep used 33,000 simulated days per run, while Q-learning used 100,000.

Both the sweep and value iteration reached the optimal score. Q-learning achieved a slightly lower mean score, although its best run also reached the optimum.

The mean regret of Q-learning was smaller than its standard deviation across seeds. Therefore, its average disadvantage in the baseline experiment should not be treated as a large or consistently observed difference.

### Experiment with a delivery fee

I selected a delivery fee of 200 tenge because it creates a meaningful economic incentive to consolidate orders instead of frequently purchasing small quantities.

The purpose was to investigate whether a more flexible policy would outperform the restricted order-up-to strategy.

| Strategy | Mean score | Score SD | Minimum score | Maximum score | Mean regret |
|---|---:|---:|---:|---:|---:|
| Order-up-to sweep | 5082.21 | 0.00 | 5082.21 | 5082.21 | 983.27 |
| Value iteration | 6065.48 | 0.00 | 6065.48 | 6065.48 | 0.00 |
| Q-learning | 5979.31 | 108.20 | 5691.61 | 6044.34 | 86.17 |

The stochastic methods were again evaluated over ten seeds with the same main training budgets.

Value iteration achieved the highest score. Q-learning substantially outperformed the sweep, including in its lowest-scoring run.

The sweep showed no variability across seeds in this experiment. However, its consistent result was substantially below the optimum. This demonstrates that consistency alone does not imply optimality.

### Computational costs

For the shop with a delivery fee of 200 tenge:

| Strategy | Environment days | Backups | Seconds per run |
|---|---:|---:|---:|
| Order-up-to sweep | 33000 | 0 | 0.3955 |
| Value iteration | 0 | 24882 | 0.0111 |
| Q-learning | 100000 | 100000 | 3.2849 |

Value iteration was the fastest approach in the measured experiment. Its main advantage was access to the transition model, which removed the need to collect simulated experience.

However, an expected Bellman backup over a transition distribution is not computationally identical to a sampled Q-learning update. The backup counts should therefore not be compared without considering the type of operation performed.

The execution times are also specific to the hardware and software environment used.

### Experience budget comparison

The following measurements were obtained using the delivery fee of 200 tenge and ten random seeds.

| Q-learning days | Actual sweep days | Q-learning mean regret | Q-learning regret SD | Sweep mean regret |
|---:|---:|---:|---:|---:|
| 1000 | 2200 | 641.80 | 355.29 | 1004.19 |
| 3000 | 2200 | 351.45 | 221.33 | 1004.19 |
| 10000 | 9900 | 204.64 | 203.23 | 1004.19 |
| 30000 | 29700 | 46.21 | 40.47 | 983.27 |
| 100000 | 99000 | 86.17 | 108.20 | 983.27 |

The actual budgets differ slightly because the sweep evaluates complete simulation episodes. Its minimum budget was 2200 days, meaning that the smallest comparison was not strictly equal in terms of sampled experience.

Q-learning generally benefited from additional experience. However, its mean regret increased from 46.21 at 30,000 days to 86.17 at 100,000 days.

This demonstrates that additional experience does not guarantee a monotonically improving final policy under the selected learning parameters.

The sweep improved only slightly as its budget increased. This is consistent with the limitation imposed by its restricted policy family.

### Why regret and identical seeds were used

Regret measures the difference between a policy's score and the optimal benchmark under the same shop conditions.

This makes it easier to interpret the quality of a strategy when delivery costs change. Percentage comparisons can become misleading when discounted returns are negative or close to zero.

Using identical seeds provides a more controlled comparison between the stochastic methods. It reduces unnecessary differences caused by selecting unrelated random conditions, although it does not guarantee identical trajectories.

Value iteration is deterministic and does not require repeated random seeds.

## 4. The choice, and what would reverse it

My primary recommendation is value iteration for a shop manager who has reliable information about demand probabilities, inventory dynamics and operating costs.

For this manager, an accurate transition model is available, and collecting additional experience from real shop operations may be expensive or time-consuming.

Without a delivery fee, value iteration and the sweep both achieved a score of 8460.22 tenge. Q-learning achieved a mean score of 8421.02 tenge, with a mean regret of 39.20.

With a delivery fee of 200 tenge, value iteration achieved a score of 6065.48 tenge. The sweep had a mean regret of 983.27, while Q-learning had a mean regret of 86.17.

Value iteration also required no sampled environment days and completed its run in approximately 0.0111 seconds in the delivery-fee experiment.

For a manager with an accurate model, these results make value iteration the strongest choice in terms of measured policy quality and computational efficiency.

However, the recommendation would change under different conditions.

### When I would choose order-up-to sweep

I would recommend the sweep for a manager operating under conditions similar to the original shop, especially when there is no significant fixed ordering cost and simplicity is important.

The sweep achieved the same optimal score as value iteration in the baseline experiment. Its policy is also easy for employees to understand and apply.

If an accurate transition model were unavailable, the sweep could provide a practical solution using simulation alone.

### When I would choose Q-learning

I would recommend Q-learning for a manager who does not have a reliable transition table but has access to sufficient experience through a realistic simulator.

Under the delivery-fee conditions, Q-learning achieved much lower regret than the sweep.

At a budget of 30,000 days, Q-learning achieved a mean regret of 46.21, compared with 983.27 for the sweep using 29,700 days.

This supports Q-learning as a flexible alternative when model-based optimisation is unavailable.

However, simulated experience and real business experience have different costs. A real shop cannot collect large amounts of historical experience immediately, and exploratory ordering decisions may result in financial losses.

The availability and reliability of a simulator are therefore important conditions for this recommendation.

Overall, value iteration is my preferred approach when a reliable model exists. Q-learning is preferable when only experience is available and more flexible ordering decisions are needed. The sweep remains useful when a simple inventory policy is already sufficient.

## 5. What this comparison cannot settle

The experiment provides useful evidence, but its conclusions have several limitations.

First, the investigation used one synthetic shop under different delivery-fee conditions. It does not demonstrate that the same ranking would hold for other demand distributions, inventory capacities or business environments.

Second, the stochastic methods were evaluated using ten seeds. A larger number of independent runs would provide more reliable estimates of variability.

In the baseline experiment, Q-learning's mean regret of 39.20 was smaller than its score standard deviation of 41.49.

In the delivery-fee experiment, its mean regret of 86.17 was also smaller than its standard deviation of 108.20.

Furthermore, the increase in mean regret between 30,000 and 100,000 training days is small relative to the variability at the larger budget. Therefore, the results do not establish that longer training systematically reduces performance.

Third, the learning-rate schedule and exploration parameters were held fixed. The experiment did not establish whether different values of alpha, epsilon or the learning-rate half-life would produce better results.

Fourth, the experience budgets were not perfectly identical. The sweep required complete simulation episodes and had a minimum budget that affected the smallest comparison.

Fifth, the exact scoring function assumes that the supplied shop model correctly represents the environment. The experiment cannot establish how value iteration would perform when the available transition model is inaccurate.

Finally, the measured execution times exclude the practical effort required to construct and maintain a reliable model of a real shop.

To make the comparison more reliable, I would repeat the experiments with additional independent seeds, different delivery fees, alternative demand distributions and several Q-learning parameter settings.

I would also investigate the effect of inaccurate transition probabilities on value iteration and compare policy performance under changing demand.

These limitations temper my recommendation. Value iteration is optimal for the supplied model, but this does not establish that it is universally the best inventory management strategy.

## 6. AI-use declaration

I used OpenAI ChatGPT to assist me with the decomposition, implementation and analysis of this laboratory assignment.

For the decomposition, ChatGPT helped identify the main subproblems, define their responsibilities, describe their inputs and outputs, and explain the data flow between the computational components.

For the programming part, ChatGPT generated implementations of the Bellman backup, epsilon-greedy action selection and Q-learning update functions. It also explained the purpose of these functions and the mathematical principles underlying them.

ChatGPT suggested the delivery fee used in the second experiment and explained why a fixed ordering cost could favour more flexible inventory policies.

I inserted the suggested implementations into the original Google Colab notebook and executed the notebook. The supplied Bellman backup and Q-learning tests passed, and the final cell successfully generated the results.json file.

ChatGPT also assisted with interpreting the experimental results, comparing the computational costs, identifying limitations and drafting this justification.

All experimental measurements reported in this document were obtained from the results.json file generated by my completed notebook. The original shop environment, testing functions, simulation drivers and scoring procedure were retained.

AI assistance included code generation and substantial written drafting rather than proofreading alone. I acknowledge this contribution and understand that I am responsible for the submitted work and for being able to explain the algorithms and conclusions presented.
