# Optimizing Ticket Revenue in Vietnam's Public Transportation

MILP-based fare optimization framework for Hanoi's metro-bus network using incentive design to balance ridership and maximize revenue.

## Problem Statement

Hanoi's transit system faces critical challenges:
- **Fare imbalances:** Metro (₫8-15k) vs Bus (₫7-12k) creates uneven demand
- **Capacity constraints:** Peak-hour metro overcrowding, off-peak bus underutilization
- **Financial pressure:** Rising costs (₫410.2B bus subsidies, ₫709M metro lifetime deficit)
- **Modal competition:** 154 bus routes vs 2 metro lines with overlapping coverage

**Goal:** Maximize net ticket revenue while achieving balanced 50:50 ridership split between modes through fare incentive design.

## Methodology

### MILP Formulation

**Objective:**
```
Maximize: (β × Metro Revenue) + (α × Bus Revenue) - Penalty Cost

where α, β ∈ [1.0, 1.20] are incentive multipliers
```

**Key Constraints:**
- Assignment: Each passenger group → 1 metro trip OR 1 bus trip OR unserved
- Capacity: ∑(passengers assigned) ≤ vehicle capacity (Zk, Zf)
- Time compatibility: Arrival time ≤ Departure time
- Binary decisions: xgk, xgf, yg ∈ {0,1}

**Decision Variables:**
- `xgk`: Group g assigned to metro trip k
- `xgf`: Group g assigned to bus trip f  
- `yg`: Group g unserved (penalty C₀ per passenger)

### Data Configuration

**Version 2_Final** (Main Analysis):
- **Bus:** 35 trips (Routes 14, 18, 26, 27, 34, 36, BRT01), 2,100 total seats
- **Metro:** 2 trips (Line 2A + Line 3), 1,904 total seats  
- **Passengers:** 26 groups (20-80 persons each), 07:00-08:00 window
- **Binary variables:** 988 (26 groups × 37 trips + 26 unserved flags)

All data synthetically generated in Python with realistic parameters (fares, capacities, arrival times).

## Key Results

### Optimal Solution
**Scenario:** α = 1.20, β = 1.20  
- **Net Revenue:** 16.56M VND (max among 25 tested pairs)
- **Bus Revenue:** 7.58M VND (55% share when α=1.20, β=1.00)
- **Metro Revenue:** 6.22M VND  
- **Unserved:** 0 passengers (full capacity sufficient)

### Sensitivity Insights

| Scenario | α | β | Bus Share | Metro Share | Objective (M VND) |
|----------|---|---|-----------|-------------|-------------------|
| Baseline | 1.00 | 1.00 | 40% | 60% | 13.80 |
| Balanced | 1.10 | 1.05 | 50% | 50% | 14.90 |
| Bus-favored | 1.20 | 1.00 | 55% | 45% | 15.30 |
| Metro-favored | 1.00 | 1.20 | 8% | 92% | 16.00 |
| **Optimal** | **1.20** | **1.20** | **39%** | **61%** | **16.56** |

**Key Finding:** Modest fare incentives (≤20%) effectively shift mode share without extreme policy changes.

### Visualizations

**Heatmap:** Total objective peaks at (1.20, 1.20) with "high-revenue plateau" at α,β ≥ 1.10.

**Contour Plot:** 50%-50% balance achieved near (α=1.10, β=1.05).

**Line Plots:** 
- Fixed α=1.20, varying β: Bus share drops from 55% → 20% as β increases 1.00 → 1.20
- Fixed β=1.20, varying α: Bus share rises from 8% → 39% as α increases 1.00 → 1.20

## Business Applications

**For Transit Authorities:**
- Design fare promotions (e.g., 10% bus discount via α=1.10)
- Balance load to reduce metro overcrowding
- Maximize revenue under subsidy constraints

**For Policymakers:**
- Evidence-based fare structure decisions
- Modal share targets (e.g., "50% bus, 50% metro")
- Coordination between competing transit modes

## Limitations & Future Work

**Current Constraints:**
- **Scale:** Limited to 26 groups (CPLEX 1000-variable cap)
- **Single-leg trips:** No multi-modal transfers modeled
- **Fixed pricing:** Fares are parameters, not optimized
- **No operational costs:** Excludes fuel, labor, maintenance

**Improvements:**
1. **Scalability:** 
   - Commercial CPLEX license (remove 1000-variable limit)
   - Decomposition methods (Lagrangian relaxation, Benders)
   - Metaheuristics for 100+ groups

2. **Realism:**
   - Multi-leg assignments (bus → metro transfers)
   - Dynamic pricing (time-of-day fares)
   - Incorporate operational costs in objective

3. **Validation:**
   - Empirical GPS data from Hanoi Metro/Bus
   - Passenger survey for price elasticity
   - Actual subsidy budgets and ridership statistics

## Theoretical Foundation

**Inspired by:** Hu et al. (2024) - "Optimization of Ticket Pricing for High-Speed Railway"

**Key Differences:**
- **Context:** Urban metro-bus vs intercity HSR-air
- **Pricing:** Fixed fares + incentive multipliers vs dynamic ticket prices
- **Behavior:** Simplified demand (α,β weights) vs full rational choice (time, cost, schedule)
- **Scale:** 26 groups (CPLEX free) vs 399 groups (CPLEX full)