# PPO Skill

## Purpose
Implement and modify the Proximal Policy Optimization (PPO) algorithm.

## Algorithm Overview
PPO is an on-policy RL algorithm that stabilizes policy updates using a clipped surrogate objective.

## Core Components
Policy Network
Value Network
Rollout Buffer (on-policy)

## PPO Loss

Policy loss:
L = min(r_t * A_t, clip(r_t, 1-eps, 1+eps) * A_t)

Value loss:
MSE(V(s), return)

Entropy bonus encourages exploration.

## Training Flow

1. Collect rollouts
2. Compute advantages (GAE)
3. Compute returns
4. Optimize PPO loss for several epochs

## Codex Guidelines

- Always use stored old log_probs
- Normalize advantages
- Keep PPO strictly on-policy