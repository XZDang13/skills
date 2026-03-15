# RL Trainer Skill

## Purpose
Define the training orchestration logic for RL algorithms.

## Typical Trainer Loop

1. Initialize environment and agent
2. Collect experience
3. Store experience in buffer
4. Perform gradient updates
5. Log metrics
6. Evaluate periodically

## Trainer Responsibilities

- manage rollout collection
- schedule optimization steps
- logging
- checkpointing

## Codex Guidelines

Trainer should remain algorithm-agnostic when possible.
Algorithm-specific logic should remain inside the agent.