# Product Context

## Purpose

The Gilded Rose kata is a learning exercise designed to practice:
- Working with legacy code
- Refactoring complex conditional logic
- Test-driven development
- Mutation testing

## The Problem

The original `UpdateQuality()` method contains deeply nested conditionals that are difficult to understand, modify, and test. The business rules are embedded in the implementation rather than being explicit.

## User Experience Goals

### For Developers

- **Confidence**: Tests provide certainty that refactoring preserves behavior
- **Clarity**: Tests document business rules explicitly
- **Maintainability**: Easy to add new item types or modify existing rules
- **Quality**: Mutation testing ensures tests are effective, not just present

### How It Should Work

1. Developer runs mutation testing tool (Stryker.NET)
2. Tool creates mutants (small code changes) of `GildedRose.cs`
3. Test suite must kill all mutants (detect all changes)
4. 100% mutation score indicates comprehensive test coverage

## Why Mutation Testing?

Traditional code coverage can show 100% line coverage but still miss critical test cases. Mutation testing validates that tests actually verify behavior, not just execute code paths.

### Example

```csharp
// Original
if (quality > 0) { quality--; }

// Mutant 1: Change boundary
if (quality >= 0) { quality--; }

// Mutant 2: Remove condition
quality--;

// Mutant 3: Change operator
if (quality < 0) { quality--; }
```

Tests must detect all these mutations to achieve 100% mutation score.

## Benefits of This Approach

- Forces comprehensive test cases
- Identifies weak or missing assertions
- Validates edge cases and boundary conditions
- Provides measurable quality metric
