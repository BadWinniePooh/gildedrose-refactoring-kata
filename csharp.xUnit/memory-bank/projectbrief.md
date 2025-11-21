# Project Brief: Gilded Rose Refactoring Kata

## Project Overview

The Gilded Rose is a classic refactoring kata that simulates an inventory management system for a fantasy inn. The system tracks items with varying quality degradation rules based on their type and age.

## Core Goal

Refactor the legacy `GildedRose.UpdateQuality()` method while maintaining exact behavioral compatibility with the original implementation.

## Current Iteration Goal

Create a xUnit test harness that achieves **100% mutation score** for the business logic in `GildedRose.cs`.

## Business Rules

The system manages items with three properties:
- **Name**: Item identifier
- **SellIn**: Days remaining until sell-by date
- **Quality**: Item value (0-50, except Sulfuras)

### Quality Update Rules

1. **Normal Items**: Quality decreases by 1 per day, 2 per day after sell-by date
2. **Aged Brie**: Quality increases by 1 per day, 2 per day after sell-by date
3. **Backstage Passes**: Quality increases by:
   - 1 when SellIn > 10
   - 2 when 6 ≤ SellIn ≤ 10
   - 3 when 1 ≤ SellIn ≤ 5
   - Drops to 0 after concert (SellIn < 0)
4. **Sulfuras**: Legendary item, never decreases in quality or SellIn
5. Quality is never negative and never exceeds 50 (except Sulfuras at 80)

## Project Constraints

- Cannot modify the `Item` class
- Must maintain backward compatibility
- Must use strict TDD methodology
- All changes must follow git conventions

## Success Criteria

- 100% mutation score on `GildedRose.UpdateQuality()` method
- All tests pass
- Tests are maintainable and document business rules clearly
- Tests follow xUnit best practices
