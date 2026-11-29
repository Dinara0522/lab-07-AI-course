# Justification: choosing a route for the shop's ordering policy

## Recommendation

For a shop manager who can sample daily shop experience but does not have a trusted transition model, I recommend **Q-learning** for this experiment. It learns from sampled days rather than requiring the transition table. In the tested shop, it reached a mean regret of 39.2 tenge over ten seeds at the original delivery fee, and a mean regret of 34.4 tenge at a fixed delivery fee of 300 tenge after 100,000 experience days. Its variability was not zero (SD 41.5 and 51.1 respectively), so I would not treat a single run as a guarantee.

If the shop's transition and reward model is known and reliable, **value iteration is the strongest route in this experiment**: it found the optimal policy with regret 0.0 at both tested fees and required no sampled experience days. The order-up-to sweep is a useful simple baseline, but it is less flexible because it searches only among fixed target levels.

## Evidence from the original shop (fixed delivery fee K = 0)

The exact optimum found by value iteration was 8,460.2 tenge.

| Route | Mean score (tenge) | SD | Mean regret (tenge) | Experience days | Backups |
|---|---:|---:|---:|---:|---:|
| Order-up-to sweep | 8,460.2 | 0.0 | 0.0 | 33,000 | 0 |
| Value iteration | 8,460.2 | 0.0 | 0.0 | 0 | 25,476 |
| Q-learning | 8,421.0 | 41.5 | 39.2 | 100,000 | 100,000 |

The sweep selected order-up-to level 4, matching value iteration's score. Value iteration's policy was to order up to 4 when stock is at most 3. Q-learning was close to the optimum, with mean regret 39.2 tenge over the ten seeds.

## Evidence after changing the delivery fee to K = 300

The fee sensitivity table showed that the fixed level-4 baseline becomes less effective as the delivery fee increases. At K = 300, value iteration's optimal score was 5,289.4 tenge, while the best order-up-to sweep score was 3,393.2 tenge (level 4), for regret 1,896.2 tenge.

| Route | Mean score (tenge) | SD | Mean regret (tenge) | Experience days | Backups |
|---|---:|---:|---:|---:|---:|
| Order-up-to sweep | 3,393.2 | 0.0 | 1,896.2 | 33,000 | 0 |
| Value iteration | 5,289.4 | 0.0 | 0.0 | 0 | 24,618 |
| Q-learning | 5,256.0 | 51.1 | 34.4 | 100,000 | 100,000 |

The value-iteration policy changed from “order up to 4 when stock <= 3” at K = 0 to “order up to 6 when stock <= 1” at K = 300. This demonstrates why a state-dependent policy can respond to a fixed ordering fee while the restricted order-up-to sweep can miss the better policy.

## Equal-day-budget experiment at K = 300

The equal-budget comparison measured mean regret over the ten seeds. The sweep's actual days used are shown because its minimum was 2,200 days (one 100-day episode for each of 11 levels, and the experiment used at least two episodes).

| Budget (days) | Q-learning mean regret | Q-learning SD | Q-learning max regret | Sweep days used | Sweep mean regret | Sweep max regret |
|---:|---:|---:|---:|---:|---:|---:|
| 1,000 | 749.4 | 438.9 | 1,506.4 | 2,200 | 1,973.0 | 2,434.2 |
| 3,000 | 367.9 | 322.0 | 1,122.5 | 2,200 | 1,973.0 | 2,434.2 |
| 10,000 | 302.5 | 337.0 | 958.3 | 9,900 | 1,919.3 | 2,126.4 |
| 30,000 | 79.2 | 60.1 | 194.8 | 29,700 | 1,896.2 | 1,896.2 |
| 100,000 | 34.4 | 51.1 | 163.5 | 99,000 | 1,896.2 | 1,896.2 |

In this experiment, Q-learning's mean regret was below the sweep's at every listed budget. Its mean regret decreased as the budget increased, though the seed spread shows that learning is stochastic. The sweep evaluates a limited family of fixed target-level policies, so spending more days does not overcome that policy-family restriction in this shop.

## When I would change the recommendation

- I would choose **value iteration** instead of Q-learning if the transition and reward model were available, validated and small enough to compute over. In this experiment it achieved zero regret without experience days.
- I would choose the **order-up-to sweep** if a simple interpretable baseline were needed, the manager wanted a very restricted policy, or model/learning implementation costs outweighed the value of a more flexible policy. It was optimal at K = 0 in this particular shop.
- I would reconsider Q-learning if demand or shop dynamics changed materially, if the state representation were insufficient, if experience were costly or unsafe to collect, or if its variability and convergence were unacceptable. The tested synthetic environment does not establish how it behaves under changing real-world demand.

## Limitations

The shop and demand are synthetic, with a fixed demand distribution and the supplied inventory dynamics. The results use ten seeds and one shop configuration, so they are evidence for this experiment rather than a general guarantee. The model-based route depends on the transition/reward model being correct. Q-learning depends on sufficient sampled experience, exploration and the chosen state/action representation. The sweep only searches fixed order-up-to levels and therefore cannot represent every state-dependent policy. Timing measurements are machine-dependent and indicative only. The equal-day-budget experiment also has a minimum sweep cost of 2,200 days, so at the smallest nominal budget the sweep exceeds that budget; the notebook reports the actual days used.

## AI-use declaration

I used ChatGPT to help decompose the assignment, explain the algorithms, suggest and review implementation code, interpret the notebook outputs, and draft this justification. I ran the notebook in Google Colab, executed the supplied checks and experiments, and used the resulting outputs as the numerical evidence reported above. I reviewed the submitted code and report and am responsible for understanding, verifying and defending the work.
