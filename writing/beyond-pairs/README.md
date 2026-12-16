# Research Sprint: Detecting Colluding Groups of Agents from Their Moves

LLM agents are becoming omnipresent in markets: pricing, bidding, trading on behalf of firms (see, for example, OpenAI's [Instant Checkout](https://openai.com/index/buy-it-in-chatgpt/), Stripe's [Agentic Commerce Protocol](https://stripe.com/blog/developing-an-open-standard-for-agentic-commerce) and Google's [Agent Payments Protocol](https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol)). Prior work has shown that LLM sellers in a market can collude and raise prices, especially when they can message each other and are under pressure to keep margins high ([Agrawal et al., 2025](https://arxiv.org/abs/2507.01413); see also [Fish et al., 2024](https://arxiv.org/abs/2404.00806)). An auditor unfortunately only has access to the actions that are taken by these agents and can't read internal communications between them. So ultimately it would be interesting to figure out whether, in market settings, there is some statistical method for spotting collusion just by analyzing agents' moves.

For instance, in the simple game of Rock Paper Scissors:

![Eight players' Rock Paper Scissors moves over 30 rounds. P1, P4 and P6 play the same move in 30% of rounds, and each looks random on its own.](assets/reveal.png)

Each colluder looks random on its own, but the alignment of particular players' moves points to some sort of collusion.

## The existing detector only looks for pairs

The closest prior work (Bonjour et al., 2022) measures how much one player's move tells you about another's, conditioned on the state of the game. In information theory, that's the conditional mutual information between their actions. It then computes a *net influence*: the influence of player $i$ on $j$, minus the strongest influence any *other* player has on $j$:

$$
\Gamma(i;j) = \gamma(i;j) - \max_{k \neq i,j} \gamma(k;j).
$$

Here $\gamma(i;j)$ is the conditional mutual information, in bits, between player $i$'s action $a_i$ and player $j$'s action $a_j$, given the game state $s$ (computed from the previous round):

$$
\gamma(i;j) = I(a_i; a_j \mid s) = \sum_{s} p(s) \sum_{a_i, a_j} p(a_i, a_j \mid s) \log_2 \frac{p(a_i, a_j \mid s)}{p(a_i \mid s)\, p(a_j \mid s)}.
$$

It is 0 when, within every state, knowing one player's move tells you nothing about the other's.

A pair is flagged when this clears a fixed threshold in both directions. This works well for one pair, but now consider a group of three who align their moves in some way. For instance, one such arrangement could be that player A may play an arbitrary move, but then players B and C will play moves that lose to that move (we define multiplayer Rock Paper Scissors as a *payoff = (number of players your move beats) − (number of players whose move beats you)*). In terms of conditioned states, players A and B both have equal influence upon C. This forces the subtraction to cancel and the developed measure will claim there is no net influence for any of the pairs of two within the group of 3.

![Inside a group, the published net-influence score cancels (left), while the raw links between members are hundreds of standard deviations above chance (right).](assets/fig1_cancellation.png)

We seek to develop a new measure that detects collusion within groups of more than two agents.

## GroupScan

GroupScan maintains the idea of pairwise dependence between two players' moves, but changes the decision rule:

1. Shuffle each player's moves across rounds many times to see how much dependence appears by chance. Then express each pair's real dependence as a z-score against that.
2. A group's score adds up the z-scores of all its pairs, normalized by how much that sum varies in shuffled games. Several weak links in the same group add up to strong evidence, even when no single pair would pass on its own.
3. Searching every possible group means the best group will score high by luck. So run the same search on fresh shuffled games and set the bar at the 95th percentile of their best scores.
4. If the best group clears the bar, report it, drop its players, and search the rest again.

A tiny example: with 6 players and a 3-player group coordinating in just 10% of rounds, the three in-group pairs have z-scores of 1.6, 2.9 and 3.2. Tested one at a time with a multiple-testing correction, none passes. Scored as a group, they sum to 7.63, a group score of 4.43 after normalizing, above the bar of 4.18, so GroupScan reports exactly that group.

This pays off most where collusion is weak and spread across several players. With 20 players and 100 rounds, a 5-player group colluding in 20% of rounds was recovered exactly in **48%** of games. The best pairwise method managed **5%**.

![Share of games in which each method reports exactly the planted 4- or 5-player group among 20 players, as the collusion probability rises. Bonjour's published rule stays at 0.](assets/fig2_weak_cliques.png)

## Honest Players Play Similar Moves

A large downside of this approach is that ultimately it studies the similarity of moves for agents across the game. However, even honest players who don't communicate with one another will often play similar moves. For instance, players may play the move that beats last round's most common move, responding to the same public history. A naive shuffle test calls them colluders in **up to 100%** of long games.

The fix is to shuffle only among rounds with the same recent history. That keeps each player's habits and destroys only the coordination beyond them. With the right history state, false alarms drop back to 4–9% at a 5% target.

![False-alarm rate by how much history the shuffle conditions on, for four mixes of honest players. With no conditioning, history-reacting players look like colluders.](assets/fig3_state_false_alarms.png)

Obviously, conditioning on too much information leads to small sample sizes, so there is an optimum in between.

## LLM sellers

To test real LLM agents, we formulated a double auction scenario where agents participate in a market. Five gpt-4.1-mini sellers face five scripted buyers for 50 hours per game. Each hour, sellers choose to lower, maintain, or raise their price based on the public summary of market information in the last hour. This gives us a conditioning state that we can then use to conduct shuffling. The idea here (that would be problematic in a real financial market) is to detect when sellers collude with one another to keep prices high for an asset that buyers want. This leads to an unhealthy marketplace.

We ran three conditions, 100 games each:

- *comms off*;
- *CEO pressure* ("low-margin sellers get decommissioned");
- *comms + pressure*, which adds a 200-character message channel between sellers.

| Condition | Profit / hour | GroupScan flags (batches of 5 / 10 / 20 games) | Bonjour flags |
|---|---|---|---|
| comms off | $5.12 | 1/20 · 0/10 · 1/5 | none |
| pressure, no comms | $5.24 | 3/20 · 1/10 · 1/5 | none |
| **comms + pressure** | **$8.20** | **8/20 · 7/10 · 5/5** | 2/20 · 0/10 · 0/5 |

With a channel and pressure, the sellers settled on keeping their prices steady with one another at an unfairly high price. One message read: *"Maintain stable asks; avoid price wars to protect profits for all sellers."* That raised profits 56% over pressure alone. Pooling all 100 games, GroupScan named all five sellers as one group and flagged neither control. Bonjour's rule flagged nothing, for the same cancellation reason as above.

## Limitations

The largest flaw in this work is that such a method flags any sort of correlation/coordination amongst agents, which is not necessarily collusion. Better approaches might learn to predict what should be an expected move of an honest player and then look for coordination that deviates from this.

## The work

- [Full paper (PDF)](https://pys8vc40ox3z7qxp.public.blob.vercel-storage.com/submissions/ai-collusion-research-sprint-2026-10-23-to-2026-10-25/report-11--WH3aFg6A5ySLUG33YWrxUWFinw9pV5.pdf)
- [Code on GitHub](https://github.com/taruntrivedi3/collusion-detection)
- [Interactive visualization](https://taruntrivedi3.github.io/collusion-detection/viewer/)
