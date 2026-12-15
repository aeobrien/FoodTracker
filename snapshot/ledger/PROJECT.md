# FoodTracker — Ledger

> Frictionless, personal calorie and macro tracker with exercise-adjusted allowances, LLM-assisted food capture, and ADHD-friendly design. Built on a fork of OpenNutriTracker (Flutter).

## Status

**Lane:** personal
**Phase:** Stage 2 — Feature Development (Phases 1, 3, 5, 6 done; Phase 7 recipes in progress, see ROADMAP.md)
**Last updated:** 2026-12-15

## Subsystems

| Subsystem | Status | Doc |
|-----------|--------|-----|
| Core Domain | Built (Phase 6, Feb 2026) | [link](subsystems/core-domain.md) |
| Today Dashboard | Built (Phase 7, Feb 2026) | [link](subsystems/today-dashboard.md) |
| Friction Foundations | Built (Phase 8, Feb 2026) | [link](subsystems/friction-foundations.md) |
| Apple Health | Built (Phase 9, Feb 2026) | [link](subsystems/apple-health.md) |
| Claude API Integration | Built (Phases 11–12, Feb 2026; label scan uses OpenAI) | [link](subsystems/claude-api-integration.md) |
| Database (drift/SQLite) | Complete (Phase 5) | [link](subsystems/database.md) |

## Key Decisions

See [decisions/LOG.md](decisions/LOG.md) for the full decision log.

## Linked Projects

| Project | Relationship | Notes |
|---------|-------------|-------|
| Momentum | related-to | Both track health/habit data, potential data sharing |
| Mealie | recipe-library | Self-hosted recipe manager (private fork) on the mini. FoodTracker pulls recipes + nutrition from Mealie's API and caches them for offline logging — likely replaces the Phase 6 recipe-builder scope. Integration design: ~/Dev/Mealie/ledger/subsystems/foodtracker-integration.md |

## Open Questions

- When was this project last actively worked on?
- Are Phases 4 and 5 fully verified on device?

## Notes

Household sync, shopping, meal planning and voice capture (`lib/features/household`, `shopping`, `plan`, `said`) exist only on the `household-release-1` branch of OpenNutriTracker (186 commits ahead of its main, checked 2026-12-15), so they are not listed above as built.

Extensive existing documentation: vision statement, technical brief, workflow guide, and detailed roadmap already exist at the project root. The ledger ROADMAP.md is a migration of the existing ROADMAP.md into ledger format.
