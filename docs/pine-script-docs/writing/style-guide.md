---
source: https://www.tradingview.com/pine-script-docs/writing/style-guide
title: Style guide
exported_at: 2026-02-06T10:53:28.188Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Writing scripts](https://www.tradingview.com/pine-script-docs/writing/style-guide) / Style guide

# [Style guide](https://www.tradingview.com/#style-guide)

## [Introduction](https://www.tradingview.com/#introduction)

This style guide provides recommendations on how to name variables and organize your Pine scripts in a standard way that works well. Scripts that follow our best practices will be easier to read, understand and maintain.

You can see scripts using these guidelines published from the [TradingView](https://www.tradingview.com/u/TradingView/#published-scripts) and [PineCoders](https://www.tradingview.com/u/PineCoders/#published-scripts) accounts on the platform.

## [Naming Conventions](https://www.tradingview.com/#naming-conventions)

We recommend the use of:

-   `camelCase` for all identifiers, i.e., variable or function names: `ma`, `maFast`, `maLengthInput`, `maColor`, `roundedOHLC()`, `pivotHi()`.
-   All caps `SNAKE_CASE` for constants: `BULL_COLOR`, `BEAR_COLOR`, `MAX_LOOKBACK`.
-   The use of qualifying suffixes when it provides valuable clues about the type or provenance of a variable: `maShowInput`, `bearColor`, `bearColorInput`, `volumesArray`, `maPlotID`, `resultsTable`, `levelsColorArray`.

## [Script organization](https://www.tradingview.com/#script-organization)

The Pine Script® compiler is quite forgiving of the positioning of specific statements or the version [compiler annotation](https://www.tradingview.com/pine-script-docs/language/script-structure/#compiler-annotations) in the script. While other arrangements are syntactically correct, this is how we recommend organizing scripts:

### [<license>](https://www.tradingview.com/#license)

If you publish your open-source scripts publicly on TradingView (scripts can also be published privately), your open-source code is by default protected by the Mozilla license. You may choose any other license you prefer.

The reuse of code from those scripts is governed by our [House Rules on Script Publishing](https://www.tradingview.com/support/solutions/43000590599) which preempt the author’s license.

The standard license comments appearing at the beginning of scripts are:

### [<version>](https://www.tradingview.com/#version)

This is the [compiler annotation](https://www.tradingview.com/pine-script-docs/language/script-structure/#compiler-annotations) defining the version of Pine Script the script will use. If none is present, v1 is used. For v6, use:

### [<declaration\_statement>](https://www.tradingview.com/#declaration_statement)

This is the mandatory declaration statement which defines the type of your script. It must be a call to either [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator), [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy), or [library()](https://www.tradingview.com/pine-script-reference/v6/#fun_library).

### [<import\_statements>](https://www.tradingview.com/#import_statements)

If your script uses one or more Pine Script [libraries](https://www.tradingview.com/pine-script-docs/concepts/libraries/), your [import](https://www.tradingview.com/pine-script-reference/v6/#kw_import) statements belong here.

### [<constant\_declarations>](https://www.tradingview.com/#constant_declarations)

Scripts can declare variables qualified as “const”, i.e., ones referencing a constant value.

We refer to variables as “constants” when they meet these criteria:

-   Their declaration uses the optional `const` keyword (see our User Manual’s section on [type qualifiers](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers) for more information).
-   They are initialized using a literal (e.g., `100` or `"AAPL"`) or a built-in qualified as “const” (e.g., `color.green`).
-   Their value does not change during the script’s execution.

We use `SNAKE_CASE` to name these variables and group their declaration near the top of the script. For example:

In this example:

-   The `RST*` and `LTF*` constants will be used as tuple elements in the `options` argument of `input.*()` calls.
-   The `TT_*` constants will be used as `tooltip` arguments in `input.*()` calls. Note how we use a line continuation for long string literals.
-   We do not use [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) to initialize constants. The Pine Script runtime is optimized to handle declarations on each bar, but using [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) to initialize a variable only the first time it is declared incurs a minor penalty on script performance because of the maintenance that [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) variables require on further bars.

Note that:

-   Literals used in more than one place in a script should always be declared as a constant. Using the constant rather than the literal makes it more readable if it is given a meaningful name, and the practice makes code easier to maintain. Even though the quantity of milliseconds in a day is unlikely to change in the future, `MS_IN_DAY` is more meaningful than `1000 * 60 * 60 * 24`.
-   Constants only used in the local block of a function or [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if), [while](https://www.tradingview.com/pine-script-reference/v6/#kw_while), etc., statement for example, can be declared in that local block.

### [<inputs>](https://www.tradingview.com/#inputs)

It is **much** easier to read scripts when all their inputs are in the same code section. Placing that section at the beginning of the script also reflects how they are processed at runtime, i.e., before the rest of the script is executed.

Suffixing input variable names with `input` makes them more readily identifiable when they are used later in the script: `maLengthInput`, `bearColorInput`, `showAvgInput`, etc.

### [<function\_declarations>](https://www.tradingview.com/#function_declarations)

All user-defined functions must be defined in the script’s global scope; nested function definitions are not allowed in Pine Script.

Optimal function design should minimize the use of global variables in the function’s scope, as they undermine function portability. When it can’t be avoided, those functions must follow the global variable declarations in the code, which entails they can’t always be placed in the <function\_declarations> section. Such dependencies on global variables should ideally be documented in the function’s comments.

It will also help readers if you document the function’s objective, parameters and result. The same syntax used in [libraries](https://www.tradingview.com/pine-script-docs/concepts/libraries/) can be used to document your functions. This can make it easier to port your functions to a library should you ever decide to do so:

### [<calculations>](https://www.tradingview.com/#calculations)

This is where the script’s core calculations and logic should be placed. Code can be easier to read when variable declarations are placed near the code segment using the variables. Some programmers prefer to place all their non-constant variable declarations at the beginning of this section, which is not always possible for all variables, as some may require some calculations to have been executed before their declaration.

### [<strategy\_calls>](https://www.tradingview.com/#strategy_calls)

Strategies are easier to read when strategy calls are grouped in the same section of the script.

### [<visuals>](https://www.tradingview.com/#visuals)

This section should ideally include all the statements producing the script’s visuals, whether they be plots, drawings, background colors, candle-plotting, etc. See the Pine Script user manual’s section on [Z-index](https://www.tradingview.com/pine-script-docs/visuals/overview/#z-index) for more information on how the relative depth of visuals is determined.

### [<alerts>](https://www.tradingview.com/#alerts)

Alert code will usually require the script’s calculations to have executed before it, so it makes sense to put it at the end of the script.

## [Spacing](https://www.tradingview.com/#spacing)

A space should be used on both sides of all operators, except unary operators (`-1`). A space is also recommended after all commas and when using named function arguments, as in `plot(series = close)`:

## [Line wrapping](https://www.tradingview.com/#line-wrapping)

[Line wrapping](https://www.tradingview.com/pine-script-docs/language/script-structure/#line-wrapping) can make long lines of code easier to read by defining a *single line* of code across *multiple* lines in the script. Generally, scripts can wrap lines using any indentation length that is *not* a multiple of four, because the four-space or tab indentation defines [local blocks](https://www.tradingview.com/pine-script-docs/faq/programming/#what-does-scope-mean) in Pine.

However, if a wrapped line is enclosed in *parentheses*, such as in function calls or parameter declarations, it can use any indentation length without restriction, *including* a multiple of four. For example:

Line wrapping is also useful when working with long [strings](https://www.tradingview.com/pine-script-docs/concepts/strings/). For example, instead of defining a lengthy string on a single line of code, programmers can split that string into smaller parts and [concatenate](https://www.tradingview.com/pine-script-docs/concepts/strings/#concatenation) them using the [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) operator to wrap the expression across multiple lines for readability:

It is possible to use various line wrapping styles within the same script and even within the same expression, as seen in the first example above. To keep the code organized and easy to read, we recommend maintaining a *consistent* line wrapping style within the same script where possible. For instance, programmers can choose to align wrapped lines to their nearest tab space, or to wrap lines minimally only once they exceed the Pine Editor’s line length guide.

This example script shows a consistent line wrapping style that lists each argument in a function call on a wrapped line indented by four spaces. It wraps the function’s closing parentheses on a separate line without indentation to align it vertically with the beginning of the expression and signify the end of the wrapped code:

## [Vertical alignment](https://www.tradingview.com/#vertical-alignment)

Vertical alignment using tabs or spaces can be useful in code sections containing many similar lines such as constant declarations or inputs. They can make mass edits much easier using the Pine Editor’s multi-cursor feature (`ctrl` + `alt` + `🠅`):

## [Explicit typing](https://www.tradingview.com/#explicit-typing)

Including the type of variables when declaring them is not required. However, it helps make scripts easier to read, navigate, and understand. It can help clarify the expected types at each point in a script’s execution and distinguish a variable’s declaration (using `=`) from its reassignments (using `:=`). Using explicit typing can also make scripts easier to [debug](https://www.tradingview.com/pine-script-docs/writing/debugging/).
