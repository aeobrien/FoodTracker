# Core Domain

## Overview

Pure calculation engine for the app — allowance model, macro scaling, day boundary logic, meal slot suggestion, Atwater validation, recipe nutrition, weekly aggregation, and DailyStats recomputation. No UI, no database access. All functions are pure and testable.

## Status

**Current state:** Built (Phase 6, 21 Feb 2026). The calculation code is in `OpenNutriTracker/lib/core/utils/calc/` (for example `calorie_goal_calc.dart`, `macro_calc.dart`). The "pure, no database" rule below applies to these calculation functions; the use cases in `lib/core/domain/usecase/` that call them do read repositories.
**Last updated:** 2026-12-13

## Connections

| Connects To | Interface | Notes |
|-------------|-----------|-------|
| Today Dashboard | Function calls | Dashboard displays calculated values |
| Database | Repository layer | Repositories call domain functions for recomputation |
| Apple Health | Via allowance model | Active calories feed into earned calculation |

## Design Notes

- Allowance: `allowance = base_target + (active_calories × multiplier)`
- Macro scaling: proportional by default, per-macro override supported
- Day boundary: configurable start hour (default 2 AM)
- Atwater check: `(P×4) + (C×4) + (F×9)`, adjust for fibre. Flag >15% deviation.
- All values stored as per-100g, scaled at calculation time.

## Open Questions

- None currently
