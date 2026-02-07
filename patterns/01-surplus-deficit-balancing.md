# Pattern 01 — Surplus–Deficit Balancing

## Intent
Redistribute limited resources from locations with excess capacity
to locations experiencing shortage, while respecting operational
constraints and minimizing unnecessary movement.

This pattern appears across logistics, mobility, energy,
telecommunications, and public infrastructure systems.

---

## Problem Context

Many operational systems operate under the same structure:

- Resources are distributed across multiple locations
- Demand varies unevenly over time and space
- Total supply is fixed or slow to replenish
- Imbalance creates service degradation

Examples:
- Bikes across stations
- Vehicles across depots
- Energy across substations
- Bandwidth across network nodes
- Staff across shifts or locations

---

## Core Idea

At any decision point:

- **Surplus nodes** have more resources than they need
- **Deficit nodes** have less than they need
- The system transfers resources from surplus → deficit

This is **not optimization-first**.
It is a *stabilization* pattern.

---

## Canonical Structure

1. Measure current inventory per node
2. Define a baseline (mean, target, threshold, policy)
3. Compute excess = inventory − baseline
4. Classify nodes:
   - excess > 0 → donors
   - excess < 0 → receivers
5. Transfer resources subject to limits:
   - max moves
   - cost
   - time
   - safety or policy constraints

---

## Why This Pattern Exists

- It is explainable
- It degrades gracefully
- It works with partial or noisy data
- It avoids overfitting to forecasts
- It supports human review

In real operations, **stability beats theoretical optimality**.

---

## Common Failure Modes

- Ignoring transfer cost
- Oscillation due to overreaction
- Treating forecasts as ground truth
- Optimizing locally without global awareness
- Removing human override capability

---

## Variants

- Demand-weighted baseline
- Time-windowed smoothing
- Cost-aware transfers
- Priority-based receivers
- Partial fulfillment strategies

---

## Relationship to Machine Learning

ML can:
- estimate demand
- detect emerging imbalance
- classify urgency

ML should **not** directly decide transfers without constraints.
This pattern acts as the governance layer around predictions.

---

## When NOT to Use This Pattern

- When resources are indivisible
- When movement cost dominates value
- When regulatory constraints forbid redistribution
- When imbalance is intentional (policy-driven)

---

## Example Systems

- Bike rebalancing platforms
- Fleet repositioning
- Warehouse inventory management
- Grid load balancing
- Emergency resource allocation

---

## Summary

Surplus–deficit balancing is the **first pattern of operational intelligence**.
It is simple, robust, and trustworthy.

Most mature decision systems implement this pattern
before attempting more advanced optimization.

