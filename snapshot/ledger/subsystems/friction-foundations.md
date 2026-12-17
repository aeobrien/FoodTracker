# Friction Foundations

## Overview

The features that make logging fast and frictionless — portion memory, quick increment buttons, favourites, improved recents, inline editing, swipe-to-delete with undo, draft state persistence, and meal slot auto-suggestion. These are core product, not polish.

## Status

**Current state:** Built (Phase 8, 22 Feb 2026; quick-add draft persistence added 16 Jun 2026). Favourites and recents are on the add-meal screen (`OpenNutriTracker/lib/features/add_meal/presentation/add_meal_screen.dart`); swipe-to-delete is in `lib/core/presentation/widgets/intake_card.dart`.
**Last updated:** 2026-12-13

## Connections

| Connects To | Interface | Notes |
|-------------|-----------|-------|
| Today Dashboard | UI integration | Inline editing, swipe delete on home screen |
| Database | Repository layer | Portion memory, favourites, recents queries |

## Design Notes

- Portion memory: store last_used_grams on food_items, default to it next time
- Favourites: star/pin system, shown above recents on add_meal screen
- Draft persistence: in-progress logging state survives app switches
- One-tap re-log from recents with same amount

## Open Questions

- None currently
