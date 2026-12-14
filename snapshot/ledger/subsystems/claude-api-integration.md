# Claude API Integration

## Overview

LLM-powered features: nutrition label extraction from photos and recipe creation from text/URLs. Both use the user's own API key, but two providers: label scan calls OpenAI (`gpt-4o-mini`, `lib/features/label_scan/data/data_source/openai_data_source.dart`) and the recipe builder calls Claude (`lib/features/recipes/data/data_source/claude_recipe_data_source.dart`). Designed as an optional enhancer — core logging never depends on it.

## Status

**Current state:** Built (Phase 11 label scan and Phase 12 recipe builder, 24 Feb 2026; label-scan fallbacks finished 16 Jun 2026).
**Last updated:** 2026-12-13

## Connections

| Connects To | Interface | Notes |
|-------------|-----------|-------|
| Database | FoodItem creation | Extracted labels saved as reusable food items |
| Friction Foundations | "Not found" flow | Barcode miss → offer photo capture |

## Design Notes

- User's API key stored in flutter_secure_storage (not SQLite)
- EXIF stripped from photos before sending
- Client-side Atwater validation on extracted data
- Offline fallback: queue photo locally, process when online
- Also powers recipe creation (text-to-recipe, URL-to-recipe)

## Open Questions

- None currently
