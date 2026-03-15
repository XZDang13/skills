# Replay Buffer Skill

## Purpose
Store and sample experience tuples.

## Transition Format
(obs, action, reward, next_obs, done)

## API
add()
sample()
reset()

## Types
On-policy buffer
Off-policy replay buffer
Trajectory buffer