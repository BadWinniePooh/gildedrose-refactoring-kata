# Active Context

## Current Iteration Focus

**Goal**: Create xUnit test harness achieving 100% mutation score for `GildedRose.UpdateQuality()`.

## Recent Changes

None yet - this is the first iteration with memory bank.

## Next Steps

### Phase 1: Setup and Baseline
1. Install Stryker.NET mutation testing tool
2. Create Stryker configuration file
3. Run baseline mutation test to establish starting point
4. Document initial mutation score and survival patterns

### Phase 2: Test Development (Strict TDD)

Each cycle follows Red-Green-Refactor:

#### Cycle 1: Normal Item - Before Sell Date
- **Red**: Test that normal item quality decreases by 1 before sell date
- **Green**: Minimal code to pass (may just be running existing logic)
- **Refactor**: None needed yet

#### Cycle 2: Normal Item - Quality Boundary at 0
- **Red**: Test that normal item quality never goes below 0
- **Green**: Verify boundary condition passes
- **Refactor**: Extract test helper if duplication appears

#### Cycle 3: Normal Item - After Sell Date
- **Red**: Test that normal item quality decreases by 2 after sell date
- **Green**: Verify double degradation
- **Refactor**: None needed yet

#### Cycle 4: Aged Brie - Basic Increase
- **Red**: Test that Aged Brie quality increases by 1
- **Green**: Verify increase logic
- **Refactor**: Consider test data builder pattern

#### Cycle 5: Aged Brie - Quality Cap at 50
- **Red**: Test that Aged Brie quality never exceeds 50
- **Green**: Verify boundary condition
- **Refactor**: Extract quality boundary constants if duplication

#### Cycle 6: Aged Brie - After Sell Date
- **Red**: Test that Aged Brie increases by 2 after sell date
- **Green**: Verify double increase
- **Refactor**: Group related tests

#### Cycle 7-11: Backstage Passes
- Cycle 7: >10 days (+1)
- Cycle 8: 10-6 days (+2)
- Cycle 9: 5-1 days (+3)
- Cycle 10: Quality cap at 50
- Cycle 11: After concert (0)

#### Cycle 12-13: Sulfuras
- Cycle 12: Quality never changes
- Cycle 13: SellIn never changes

#### Cycle 14-17: Edge Cases
- Cycle 14: Multiple items in single update
- Cycle 15: Multiple update cycles
- Cycle 16: All boundaries combined
- Cycle 17: SellIn transitions

### Phase 3: Mutation Score Optimization
1. Run Stryker to identify surviving mutants
2. For each surviving mutant:
   - **Red**: Write test that would kill the mutant
   - **Green**: Verify test kills the mutant
   - **Refactor**: Remove redundant or weak tests
3. Iterate until 100% mutation score achieved

### Phase 4: Cleanup and Documentation
1. Review all tests for clarity
2. Ensure test names document business rules
3. Remove any redundant tests
4. Final Stryker run to confirm 100%

## Active Decisions

### Mutation Testing First
Rather than writing tests blindly, we'll:
1. Run Stryker early to see what mutations survive
2. Let surviving mutants guide test creation
3. Focus on killing mutations, not just coverage

### Test Naming Convention
Use descriptive names that document the business rule:
```csharp
[Fact]
public void NormalItem_QualityDecreasesByOne_BeforeSellDate()

[Theory]
[InlineData(0, 0)]  // At boundary
[InlineData(1, 0)]  // Would go negative
public void NormalItem_QualityNeverBelowZero(int startQuality, int expectedQuality)
```

### Test Data Strategy
Use `[Theory]` and `[InlineData]` for:
- Boundary value testing
- Multiple similar scenarios
- Exhaustive coverage of input ranges

Use individual `[Fact]` tests for:
- Complex scenarios
- Tests requiring extensive setup
- Tests documenting specific business rules

## Important Patterns and Preferences

### Strict TDD Compliance
- Never write production code without a failing test first
- Make smallest possible change to pass test
- Refactor only after green, one step at a time
- Commit after each phase: Red, Green, and each Refactor step

### Git Commit Strategy
- Every test addition: `test: should verify [behavior]`
- Every refactoring: `refactor: [specific refactoring name]`
- Documentation: `docs: update [file] with [reason]`

### Mutation Testing Insights
Common mutation operators to watch for:
- **Arithmetic**: `+` ↔ `-`, `++` ↔ `--`
- **Relational**: `>` ↔ `>=`, `<` ↔ `<=`, `==` ↔ `!=`
- **Conditional**: `&&` ↔ `||`, remove condition
- **Statement**: Remove line, negate condition
- **Assignment**: Remove assignment

## Learnings and Project Insights

### Why Existing Tests Are Insufficient
1. `GildedRoseTest.foo()` - Placeholder test that expects failure
2. `ApprovalTest` - Snapshot test that verifies behavior but:
   - Only checks final state, not intermediate values
   - Doesn't verify individual business rules
   - Won't catch many mutations (e.g., `quality - 1` vs `quality - 2`)

### Mutation Testing vs Code Coverage
- 100% line coverage ≠ good tests
- Mutation score measures test effectiveness
- Goal: Every code change should break at least one test

### Expected Challenge Areas
1. Backstage pass logic (multiple conditionals)
2. Quality boundary enforcement (50, 0)
3. SellIn transition points (0, 6, 11)
4. Interaction between multiple rules

## Current Blockers

None - ready to begin Phase 1.

## Questions for User

None at this stage. All information needed to proceed is documented.
