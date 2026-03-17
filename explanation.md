# SARSA Explanation

SARSA stands for State-Action-Reward-State-Action.

It is an **on-policy reinforcement learning algorithm**, meaning it learns from the actions actually taken by the agent.

## Key Idea
The agent updates its knowledge based on:
(current state, current action, reward, next state, next action)

## Difference from Q-Learning
- SARSA: On-policy (follows its own actions)
- Q-Learning: Off-policy (learns optimal policy regardless of current behavior)

## Why it Matters
SARSA tends to learn **safer policies**, especially in environments like Cliff Walking where risky actions can lead to large penalties.
