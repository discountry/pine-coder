# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **Pine Script v6 documentation and development repository**. It contains exported TradingView Pine Script documentation (72 pages) for reference when writing Pine Script indicators, strategies, and libraries.

## MANDATORY: Documentation-First Workflow

**Before writing ANY Pine Script code, you MUST:**

1. **Search the documentation** in `docs/pine-script-docs/` for relevant functions, types, and concepts
2. **Verify function signatures** - correct parameters, types, and return values
3. **Check v6 compatibility** - ensure you're not using deprecated v5 syntax

```bash
# Example searches before coding
Grep pattern="ta\.sma" path="docs/pine-script-docs/"
Grep pattern="strategy\.entry" path="docs/pine-script-docs/"
Grep pattern="input\.int" path="docs/pine-script-docs/"
```

This workflow prevents:
- Using wrong function names or parameters
- Type mismatches (e.g., passing `series int` where `simple int` is required)
- Using deprecated v5 syntax in v6 scripts

## Pine Script Expertise Context

Claude should act as a **TradingView Pine Script programming expert** when working in this repository. Key expertise areas:

### Script Types
- **Indicators** (`indicator()`) - Must call at least one output function (plot, plotshape, barcolor, line.new, etc.)
- **Strategies** (`strategy()`) - Must call at least one order placement command
- **Libraries** (`library()`) - Must export at least one function, method, type, or enum

### Script Structure (Standard Order)
1. License comment (optional)
2. Version annotation: `//@version=6`
3. Declaration statement: `indicator()`, `strategy()`, or `library()`
4. Import statements
5. Constant declarations (SNAKE_CASE)
6. Inputs
7. Function declarations
8. Calculations
9. Strategy calls (for strategies)
10. Visuals (plots, drawings)
11. Alerts

### Type System
**Qualifiers** (weakest to strongest):
- `const` - Compile time, never changes
- `input` - Input time, never changes at runtime
- `simple` - Runtime first bar, then constant
- `series` - Runtime, can change each bar

**Fundamental Types**: int, float, bool, color, string

**Reference Types**: line, linefill, box, polyline, label, table, chart.point, array, matrix, map

### Key Concepts

**Execution Model**:
- Scripts execute bar-by-bar, from first to last bar
- Historical bars execute once per bar
- Realtime bars execute on every tick with rollback
- `var` - Initialize once, persist across bars
- `varip` - Persist across bars AND ticks (no rollback)

**Time Series**:
- Use `[]` operator for historical values: `close[1]` = previous bar's close
- Historical buffer limit: 5000 bars (most series), 10000 (OHLC, time)
- Use `max_bars_back()` if needed beyond auto-detected limit

**Repainting Awareness**:
- Scripts recalculate on realtime bars
- Use `barstate.isconfirmed` for confirmed bar values
- `request.security()` can cause repainting with `lookahead`

### Pine Script v6 Key Changes (from v5)
- Dynamic requests enabled by default (no need for `dynamic_requests = true`)
- Boolean values cannot be `na`
- `and`/`or` evaluate lazily (short-circuit)
- Division of const integers returns fractional values
- `timeframe.period` always includes multiplier ("1D" not "D")
- Arrays support negative indexing (-1 = last element)
- `for` loop boundaries evaluate dynamically each iteration
- `transp` parameter removed (use `color.new()`)
- `when` parameter removed from strategy functions

### Common Limitations
- Max 64 plot counts per script
- Max 500 labels/lines/boxes (configurable via `max_*_count`)
- Max 40-64 unique `request.*()` calls
- Max 100,000 collection elements
- Max 5000 historical buffer (most series)
- Compilation timeout: 2 minutes
- Execution timeout: 20-40 seconds (by account type)

### Style Guidelines
- Use `camelCase` for variables and functions
- Use `SNAKE_CASE` for constants
- Use `Input` suffix for input variables: `lengthInput`
- Explicit typing improves readability: `float ma = ta.sma(close, 14)`
- Document with annotations: `//@variable`, `//@function`, `//@param`, `//@returns`

### Debugging Techniques
- `log.info()`, `log.warning()`, `log.error()` - Pine Logs pane
- `label.new()` with tooltips for on-chart debugging
- `plot()` for numeric series visualization
- `bgcolor()` for condition visualization

## Documentation Reference

The `docs/pine-script-docs/` directory contains the complete Pine Script v6 documentation exported from TradingView. Key sections:

- `primer/` - Getting started tutorials
- `language/` - Core language concepts (execution model, type system, operators, etc.)
- `visuals/` - Plots, drawings, colors, tables
- `concepts/` - Strategies, alerts, timeframes, libraries
- `writing/` - Style guide, debugging, optimization, limitations
- `faq/` - Common questions by topic
- `migration-guides/` - Version migration (v2-v6)

## Common Type Qualifier Errors

**CRITICAL:** Many Pine Script functions require specific type qualifiers:

| Function | Parameter | Required Type | Common Error |
|----------|-----------|---------------|--------------|
| `ta.sma()` | `length` | `simple int` | Passing `series int` |
| `ta.ema()` | `length` | `simple int` | Passing `series int` |
| `ta.rsi()` | `length` | `simple int` | Passing `series int` |
| `input.int()` | `defval` | `const int` | Using variable |
| `plot()` | `title` | `const string` | Using runtime string |

**Qualifier hierarchy (weak → strong):** `const` < `input` < `simple` < `series`

Weaker types can be passed to stronger type parameters, but NOT vice versa.
