# System Patterns

## Current Architecture

The system follows a simple object-oriented design:

```
GildedRose
  └── Items: IList<Item>
  └── UpdateQuality(): void
      └── Iterates through items
          └── Applies quality rules based on item name
```

## Key Technical Decisions

### 1. Legacy Code Pattern

The current `UpdateQuality()` implementation is intentionally complex (part of the kata):
- Deeply nested conditionals (up to 6 levels)
- Multiple string comparisons for item type detection
- Implicit business rules embedded in logic flow
- Duplicated logic for different scenarios

### 2. Test Strategy for Mutation Testing

To achieve 100% mutation score, tests must be designed to kill specific mutation types:

#### Boundary Mutations
```csharp
// Kill mutations of: if (quality > 0)
[Theory]
[InlineData(0)]  // Boundary: exactly zero
[InlineData(1)]  // Just above boundary
[InlineData(-1)] // Below boundary (if reachable)
```

#### Arithmetic Mutations
```csharp
// Kill mutations of: quality = quality - 1
// Must verify exact value, not just "decreased"
Assert.Equal(expectedValue, item.Quality);
```

#### Conditional Mutations
```csharp
// Kill mutations of: if (name == "Aged Brie")
// Test both branches explicitly
[Fact] public void AgedBrie_IncreasesQuality()
[Fact] public void OtherItems_DecreaseQuality()
```

### 3. Test Organization

**Test Class Structure:**
```
GildedRoseTest
├── Normal Items
│   ├── Before sell date
│   ├── On sell date
│   └── After sell date
├── Aged Brie
│   ├── Before sell date
│   ├── On sell date
│   └── After sell date
├── Backstage Passes
│   ├── More than 10 days
│   ├── 10-6 days
│   ├── 5-1 days
│   ├── 0 days
│   └── After concert
├── Sulfuras
│   └── Never changes
└── Edge Cases
    ├── Quality boundaries (0, 50)
    ├── Multiple items
    └── Multiple updates
```

## Critical Implementation Paths

### Path 1: Quality Decrease (Normal Items)
- Before sell date: -1 per day
- After sell date: -2 per day
- Never below 0

### Path 2: Quality Increase (Aged Brie)
- Before sell date: +1 per day
- After sell date: +2 per day
- Never above 50

### Path 3: Complex Increase (Backstage Passes)
- >10 days: +1
- 6-10 days: +2
- 1-5 days: +3
- After concert: 0
- Never above 50

### Path 4: No Change (Sulfuras)
- Quality: Always 80 (or initial value)
- SellIn: Never decreases

## Design Patterns for Future Refactoring

While not implemented yet, the system could benefit from:
- **Strategy Pattern**: Different quality update strategies per item type
- **Factory Pattern**: Create appropriate strategy based on item name
- **Null Object Pattern**: For Sulfuras (no-op updates)

These patterns should be documented in comments before refactoring toward them.

## Component Relationships

```mermaid
graph TD
    A[Program.Main] --> B[GildedRose]
    B --> C[Item Collection]
    B --> D[UpdateQuality]
    D --> E[Quality Rules]
    E --> F[Name-based Logic]
    G[Tests] --> B
    G --> H[Stryker.NET]
    H --> I[Mutants]
    I --> G
```

## Testing Philosophy

**Mutation Testing Requirements:**
1. Every boundary condition must have a test
2. Every arithmetic operation must be verified with exact values
3. Every conditional branch must be explicitly tested
4. Every loop iteration must be validated
5. Multiple update cycles must be tested to catch accumulation bugs
