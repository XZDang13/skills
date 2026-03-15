# SAC Skill

## Purpose
Implement Soft Actor-Critic.

## Algorithm Overview
SAC maximizes expected reward and entropy.

Objective:
E[Q(s,a) - alpha log π(a|s)]

## Components
Actor
Twin Q networks
Target networks
Replay buffer

## Training Steps
1. Sample replay buffer
2. Update critics
3. Update actor
4. Soft update targets