# Technical Context

## Technology Stack

- **Language**: C# 
- **Framework**: .NET 8.0
- **Test Framework**: xUnit 2.6.6
- **Snapshot Testing**: Verify.Xunit 23.1.0
- **Build Tool**: dotnet CLI
- **Version Control**: Git

## Development Setup

### Build Commands

```bash
# Build solution
dotnet build GildedRose.sln -c Debug

# Run tests
dotnet test

# Run application for N days
GildedRose/bin/Debug/net8.0/GildedRose 10
```

### Project Structure

```
csharp.xUnit/
├── GildedRose/               # Main application
│   ├── GildedRose.cs        # Business logic (target for mutation testing)
│   ├── Item.cs              # Data model (cannot modify)
│   └── Program.cs           # CLI entry point
├── GildedRoseTests/         # Test project
│   ├── GildedRoseTest.cs    # Unit tests (currently placeholder)
│   ├── ApprovalTest.cs      # Snapshot tests
│   └── ApprovalTest.ThirtyDays.verified.txt
└── memory-bank/             # Agent documentation
```

## Mutation Testing Tool

**Stryker.NET** is the recommended mutation testing framework for .NET projects.

### Installation

```bash
# Install as global tool
dotnet tool install -g dotnet-stryker

# Or as local tool
dotnet new tool-manifest
dotnet tool install dotnet-stryker
```

### Configuration

Create `stryker-config.json`:

```json
{
  "stryker-config": {
    "project": "GildedRose.csproj",
    "test-projects": ["GildedRoseTests.csproj"],
    "mutation-level": "complete",
    "thresholds": {
      "high": 100,
      "low": 80,
      "break": 80
    }
  }
}
```

### Running Stryker

```bash
# Run from solution directory
dotnet stryker

# View HTML report
start StrykerOutput/reports/mutation-report.html
```

## Technical Constraints

- **Item class immutability**: Cannot modify `Item.cs` per kata rules
- **.NET 8.0**: Must maintain compatibility
- **xUnit conventions**: Use Facts, Theories, and InlineData
- **Strict TDD**: Red-Green-Refactor cycle mandatory

## Dependencies

Current test project dependencies:
- `Microsoft.NET.Test.Sdk` 17.8.0
- `Verify.Xunit` 23.1.0
- `xunit` 2.6.6
- `xunit.runner.visualstudio` 2.5.6
- `coverlet.collector` 6.0.0

## Testing Strategy

- **Unit Tests**: Focused tests for each business rule
- **Parameterized Tests**: Use `[Theory]` and `[InlineData]` for variations
- **Edge Cases**: Boundary values (0, 50, -1, 51)
- **Snapshot Tests**: Existing approval tests remain for regression
