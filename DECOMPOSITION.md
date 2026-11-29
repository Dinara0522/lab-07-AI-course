# Task decomposition: three routes to a better shop

## 1. Subproblems and boundaries

I divide the assignment into six connected subproblems. Together, they cover the path from defining the shop to producing a recommendation supported by measurements. The boundaries follow the different information requirements of the three routes and keep policy generation separate from policy evaluation.

### 1.1 Specify the shop as an inventory decision process

Define the environment independently of the learning algorithms. The state is the morning stock level, an action is the number of units ordered, and the reward is the day's profit or loss. The shop parameters include capacity, selling price, unit cost, holding cost, shortage cost, demand probabilities, starting stock, episode horizon and optional fixed delivery fee.

**Boundary:** this subproblem defines the shop dynamics and reward. It does not choose a policy or compare algorithms.

### 1.2 Establish the common evaluation rule and baseline

Define the discount factor and the exact expected discounted return from the specified starting stock in the endless shop. Evaluate the restricted order-up-to policies, which form the simulation-based baseline.

**Boundary:** this subproblem evaluates policies. It does not learn a general state-dependent policy.

### 1.3 Find a policy using value iteration

Use the known transition probabilities and expected rewards to implement the one-step Bellman optimality backup. The supplied driver repeatedly applies the backup, updates state values and extracts a policy until the stopping condition is met.

**Boundary:** this route depends on an explicit model of the shop. The student-written function computes one backup; the supplied driver owns the iteration, stopping condition, counting and scoring.

### 1.4 Find a policy using Q-learning

Implement epsilon-greedy action selection over legal orders and the one-step Q-learning update. The supplied driver generates shop experience, tracks the learning-rate schedule and constructs the resulting policy.

**Boundary:** this route learns from sampled transitions and does not use the transition table. It is separate from value iteration because its information requirements and update mechanism are different.

### 1.5 Compare the methods and test a changed shop condition

Run the order-up-to sweep, value iteration and Q-learning under the same shop, discount factor, exact scoring rule and prescribed seeds. Then introduce one positive delivery fee and repeat the comparison. Finally, allocate equal day budgets to Q-learning and the sweep to examine their sample-efficiency trade-off.

**Boundary:** this subproblem consumes policies and measurements from the previous parts. It must not change the scoring rule between routes.

### 1.6 Interpret the results and make a conditional recommendation

Use measured scores, regret, variability, sample use and computational cost together with the algorithms' principles to recommend a route for a clearly described type of shop manager. State when another route would be preferable and what the experiment cannot establish.

**Boundary:** this subproblem interprets evidence. It must not invent measurements or treat one synthetic shop as proof about all real shops.

## 2. Inputs, outputs and data flow

| Subproblem | Main inputs | Outputs |
|---|---|---|
| 1.1 Shop specification | Shop parameters; demand-probability vector; optional delivery fee | Valid shop model; simulator; legal-action information; transition probabilities and expected rewards for model-based methods |
| 1.2 Evaluation and baseline | Shop model; discount factor gamma; starting stock; candidate order-up-to levels | Exact expected discounted score for each tested order-up-to policy; common policy-scoring function and baseline results |
| 1.3 Value iteration | Transition tensor `p_next` with shape `(actions, states, next_states)`; reward matrix `reward` and legal-action mask `mask` with shape `(states, actions)`; value vector `v` with shape `(states,)`; `gamma` | Bellman lookahead matrix `q` with shape `(states, actions)`; after the supplied driver runs: converged state values, greedy policy, score and backup count |
| 1.4 Q-learning | Simulator; legal-action mask; sampled state, legal action, reward and next state; Q table; epsilon; supplied alpha; gamma; random generator | Action choices and updated Q table; after the supplied driver runs: learned policy, exact score and sampled-day count |
| 1.5 Experimental comparison | Three policies; shop parameters; gamma; common score function; prescribed ten seeds; Q-learning day budget; positive fee K; day-budget list | Per-route scores, regret, variability across seeds, environment steps, backup counts and indicative run time; fee and equal-budget comparisons; `results.json` |
| 1.6 Recommendation | Notebook outputs; `results.json`; algorithmic assumptions; manager's access to a model and available experience budget | Written recommendation, reversal conditions, limitations and AI-use declaration |

The data flow is:

1. The shop specification (1.1) supplies the simulator and, where available, the transition and reward model.
2. The common evaluator (1.2) defines the one scoring rule used to judge every returned policy and evaluates the order-up-to baseline.
3. Value iteration (1.3) consumes the explicit model and returns a model-derived policy. Q-learning (1.4) consumes sampled experience from the simulator and returns a learned policy. The order-up-to sweep uses repeated simulation of candidate fixed target levels.
4. The comparison (1.5) passes each policy to the same exact evaluator. It repeats the stochastic routes over the same seeds, then changes only the fixed delivery fee and runs the sample-budget experiment.
5. The measurements and machine-readable results flow into the recommendation (1.6).

The important distinction is between **learning inputs** and **evaluation inputs**. Q-learning does not receive the transition model to learn, and the sweep does not use a Bellman backup. However, all three policies are scored by the same exact evaluator after they have been obtained. This makes the final policy scores comparable without adding simulation noise to the score itself.

### Interfaces and validity checks

The value-iteration backup must return a numeric matrix with one row per state and one column per action. Illegal actions are excluded by the mask and must not influence the maximizing action used by the supplied driver. Transition probabilities must be valid distributions; rewards and value vectors must align with the state and action dimensions.

The epsilon-greedy chooser must return an integer action that is legal in the current state. During exploration it samples uniformly from legal actions; during exploitation it selects a highest-valued legal action. The Q update changes only the selected state-action entry, uses the supplied learning rate and discounts the best legal next-state action. The next-state maximum is retained at a calendar truncation because the shop has no terminal state.

The supplied checks test the backup on small cases and check both Q-learning helper functions. Passing unit checks is necessary, but does not alone prove that a policy is economically best; the common scoring and multi-seed comparison provide that separate evidence. Failure of value iteration to settle within the driver's safeguards would make its resulting policy unsuitable as an optimality reference. Invalid action masks or malformed transition probabilities must be treated as model/input errors rather than silently scored.

## 3. Constraints, assumptions and justification of the split

### Constraints

- The shop and prices are synthetic; conclusions apply to this specified model, not directly to a real retailer.
- The implementation uses NumPy only; no API key or GPU is required.
- The supplied shop, simulation harness, comparison logic, scoring rule and checks are provided. The student-written algorithmic pieces are the Bellman backup, epsilon-greedy choice and Q-learning update.
- All three routes must be compared on the same shop, discount factor, scoring rule and prescribed ten seeds for stochastic runs.
- The score is the exact expected discounted return from starting stock in the endless shop with the common gamma. The calendar horizon of sampled episodes is not a terminal state.
- The changed-condition experiment changes the delivery fee only. The fee is paid on a day with a positive order.
- Every quoted experimental number in the justification must come from the student's own notebook output. The notebook and `results.json` must be saved with outputs.
- `DECOMPOSITION.md` must be committed to the fork before the notebook is opened or modified; the required ordering is part of the assignment evidence.

### Assumptions

- **Markov state:** morning shelf stock is sufficient to predict the next stock and reward distribution when the order and demand are known. This relies on zero delivery lead time; with goods in transit, the state would need to include pipeline inventory.
- **Demand model:** daily demand is sampled from the fixed supplied distribution. The experiment does not model demand drift, seasonality or changing prices.
- **Lost sales:** unmet demand is lost rather than backlogged, matching the supplied reward and transition definitions.
- **Endless objective:** the manager is evaluated on an infinite-horizon discounted objective. The 100-day episode boundary used to collect Q-learning or sweep samples is only truncation, not a true terminal state.
- **Known versus unknown model:** value iteration is appropriate only when the transition and reward model are available and trustworthy. Q-learning is useful when the agent can sample experience but cannot access that model.
- **Reproducibility:** using common seeds controls one source of variation in comparisons, although ten seeds and one synthetic shop still provide limited evidence.

### Why this split, and an alternative rejected

I separated the shop definition, policy-generation routes, common evaluation, experimental comparison and written decision because they have different responsibilities and data requirements. Separating policy generation from evaluation prevents a route from being judged by a different scoring rule, while separating model-based value iteration from sample-based Q-learning makes their information and data costs explicit. The division also maps directly to the evidence expected in the notebook, `results.json` and the two written sections.

One alternative would be to split the work into three independent end-to-end route projects, each with its own environment, scoring and report. I rejected that split because each route could then use slightly different shop assumptions, random samples or scoring logic. Any score difference could be caused by those inconsistencies rather than by the algorithm. A shared shop and evaluator, with separate policy-generation modules, gives a fairer controlled comparison and clearer interfaces.

The assumption most likely to undermine the recommendation is that the supplied demand distribution and shop dynamics remain stable and correctly specified. If real demand changes over time or shelf stock alone is no longer a sufficient state, the model-based optimum and the measured ranking may not transfer to the real setting.
