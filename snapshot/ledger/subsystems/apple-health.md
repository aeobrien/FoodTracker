# Apple Health Integration

## Overview

Reads Active Energy Burned from HealthKit to calculate exercise-adjusted calorie allowance. The motivational core of the app: "I moved more, so I can eat more." Configurable multiplier (default 75%) accounts for Apple Watch estimation error.

## Status

**Current state:** Built. `OpenNutriTracker/lib/core/data/data_source/health_data_source.dart` asks for permission and reads Active Energy Burned and Weight from Apple Health (last changed 2 Sep 2026). The configurable multiplier is in code: `getExerciseMultiplier()` in `OpenNutriTracker/lib/core/data/repository/config_repository.dart` defaults to 0.75 and `setExerciseMultiplier()` changes it; `get_health_usecase.dart` applies it. (Checked 2026-12-12 against GitHub main and household-release-1; the 8 Dec note that it was not in code was wrong.)
**Last updated:** 2026-12-12

## Connections

| Connects To | Interface | Notes |
|-------------|-----------|-------|
| Core Domain | Allowance model | Active calories × multiplier = earned |
| Today Dashboard | UI display | Shows earned calories in breakdown |
| Database | DailyStats cache | Caches active_calories to avoid repeated HealthKit reads |

## Design Notes

- Uses `health` Flutter plugin + HealthKit entitlement
- Foreground refresh: re-read on app resume
- Background observer (stretch): Swift platform channel for HKObserverQuery
- Graceful denial: if permissions denied, allowance = base target, no error states

## Open Questions

- None currently
