# Environment Interface Skill

## Purpose
Standardize interaction between RL algorithms and environments.

## Core API

reset() -> observation
step(action) -> observation, reward, done, info

## Observation

Observation should be a tensor or structured dictionary.

## Action

Action must match the policy output format.

## Common Issues

- incorrect observation shapes
- action scaling mismatches
- missing done handling

## Codex Guidelines

Always validate observation and action shapes.
Ensure environment resets correctly after done.