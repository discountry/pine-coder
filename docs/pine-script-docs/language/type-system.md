---
source: https://www.tradingview.com/pine-script-docs/language/type-system
title: Type system
exported_at: 2026-02-06T10:53:11.260Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Language](https://www.tradingview.com/pine-script-docs/language/execution-model) / Type system

# [Type system](https://www.tradingview.com/#type-system)

## [Introduction](https://www.tradingview.com/#introduction)

Pine Script® uses a system of *types* and *type qualifiers* to categorize the data in a script and indicate where and how the script can use it. This system applies to all values and references in a script, and to the variables, function parameters, and fields that store them.

[Types](https://www.tradingview.com/pine-script-docs/language/type-system/#types) in Pine Script indicate the kinds of information that a script’s data represents. Some types directly represent *values*, such as numbers, logical conditions, colors, or text, while others define *structures* for special tasks, such as displaying [visuals](https://www.tradingview.com/pine-script-docs/visuals/overview/) on the chart. [Qualifiers](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers) indicate when the values of any given type are accessible, and whether those values can change across script executions.

The combination of a type and a qualifier forms a *qualified type*, which determines the operations and functions with which a value or reference is compatible.

The type system closely connects to the [execution model](https://www.tradingview.com/pine-script-docs/language/execution-model/) and its [time series](https://www.tradingview.com/pine-script-docs/language/execution-model/#time-series) structure — together, they determine how a script behaves as it runs on a dataset. Although it’s possible to write simple scripts without understanding these foundational topics, learning about them and their nuances is key to mastering Pine Script.

## [Qualifiers](https://www.tradingview.com/#qualifiers)

Pine’s type qualifiers ([const](https://www.tradingview.com/pine-script-docs/language/type-system/#const), [input](https://www.tradingview.com/pine-script-docs/language/type-system/#input), [simple](https://www.tradingview.com/pine-script-docs/language/type-system/#simple), and [series](https://www.tradingview.com/pine-script-docs/language/type-system/#series)) indicate *when* values in a script are accessible — either at compile time, input time, or runtime — and whether those values can change across script executions:

`"const"`

Established at *compile time*, when the user saves the script in the Pine Editor or applies the script to a dataset. Values qualified as “const” remain *constant* during every script execution.

`"input"`

Established at *input time*, when the system confirms input data from the script’s “Settings/Inputs” tab or the chart. Similar to “const” values, “input” values *do not change* as the script runs on the dataset.

`"simple"`

Established by the script at runtime, on the *first* available bar. On all subsequent bars, values qualified as “simple” do not change.

`"series"`

*Dynamic*. Values qualified as “series” are available at runtime, and they are the **only** values that can change across bars.

Pine Script uses the following *qualifier hierarchy* to determine the compatibility of values in a script’s calculations:

In this hierarchy, “const” is the *lowest* (*weakest*) qualifier, and “series” is the *highest* (*strongest*). Any variable, parameter, or operation that accepts a value with a specific qualifier also allows a value of the same type with a *weaker* qualifier, but **not** one that is stronger.

For instance, a function parameter that accepts a value of the “simple int” qualified type also allows a value of the “input int” or “const int” type, because “const” and “input” are *lower* than “simple” in the qualifier hierarchy. However, the parameter *cannot* accept a “series int” value, because “series” is higher in the hierarchy than “simple”.

Pine also uses this hierarchy to determine the qualifiers assigned to the results of expressions, i.e., function calls and operations. The returned types of an expression always inherit the *strongest* qualifier in the calculation. For example, an expression that performs a calculation using “input” and “simple” values returns “simple” results, because “simple” is a *stronger* qualifier than “input”.

Note that a script **cannot** change the qualifier of a returned value to one that is lower in the hierarchy to make it compatible with specific operations or functions. For instance, if a calculation returns a value qualified as “series”, the script cannot modify that value’s qualifier later to enable using it in code that requires “simple” or “const” values.

The following sections explain the behavior of each type qualifier, as well as the built-in keywords that programmers can use to specify qualifiers in their code.

### [const](https://www.tradingview.com/#const)

Values qualified as “const” are available at *compile time*, before the script starts its first execution. Compilation occurs when the user saves the script in the Pine Editor, and immediately before a script starts to run on the chart or in another location. Values with the “const” qualifier remain constant after compilation; they do not change during any script execution. All *literal values* and the results of expressions that use only values qualified as “const” automatically inherit the “const” qualifier.

The following list shows a few values of each [fundamental type](https://www.tradingview.com/pine-script-docs/language/type-system/#types). All of these represent literal values if a script includes them directly in its source code:

-   *literal int*: `1`, `-1`, `42`
-   *literal float*: `1.`, `1.0`, `3.14`, `6.02E-23`, `3e8`
-   *literal bool*: `true`, `false`
-   *literal color*: `#FF55C6`, `#FF55C6ff`
-   *literal string*: `"A text literal"`, `"Embedded single quotes 'text'"`, `'Embedded double quotes "text"'`

Scripts can [declare variables](https://www.tradingview.com/pine-script-docs/language/variable-declarations/) that hold “const” values, and use those variables to calculate other constants. In the example below, we use “const” variables to set the title of a script and its plots. The script compiles successfully, because the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) and [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) calls used in the code both require a `title` argument of the *“const string”* qualified type:

Note that:

-   All the variables above the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) call in this script have the “const” qualifier, because they hold a literal value or the result of [operations](https://www.tradingview.com/pine-script-docs/language/operators/) that use only “const” values.
-   All our “const” variables in this example have names in *uppercase snake case* so that they are easy to distinguish in the code, as recommended by our [Style guide](https://www.tradingview.com/pine-script-docs/writing/style-guide/).
-   Although the “const” variables in this script hold constant values, the script initializes them on *every bar*. The only exception is `PLOT1_TITLE`, which the script initializes only on the *first* bar, because its declaration includes the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword. See the [Declaration modes](https://www.tradingview.com/pine-script-docs/language/variable-declarations/#declaration-modes) section of the [Variable declarations](https://www.tradingview.com/pine-script-docs/language/variable-declarations/) page to learn more.

Any variable or function parameter that requires a “const” value *cannot* accept a value with the “input”, “simple”, or “series” qualifier, because “const” is the *lowest* qualifier in the [qualifier hierarchy](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers).

For example, the following script combines a literal string with the value of [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker) to set the value of a `scriptTitle` variable. Then, it attempts to use the variable as the `title` argument of the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) declaration statement, causing a *compilation error*. The `title` parameter requires a “const string” argument, but `scriptTitle` holds a value of the type *“simple string”*:

Note that:

-   The [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker) variable holds a “simple string” value because it depends on data that is available only at *runtime*. Combining this value with a literal string produces another “simple string” value, because “simple” is a stronger qualifier than “const”.
-   We did not name the `scriptTitle` variable using snake case, because our [Style guide](https://www.tradingview.com/pine-script-docs/writing/style-guide/) recommends using *lower camel case* to name variables that do not hold “const” values.

Programmers can restrict the behavior of a variable and force *constant assignments* on each execution by prefixing its declaration with the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword, followed by a [type keyword](https://www.tradingview.com/pine-script-docs/language/type-system/#types) or type identifier. If a variable includes [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) in its declaration, the script cannot *change* its value with the reassignment or compound assignment [operators](https://www.tradingview.com/pine-script-docs/language/operators/). This restriction applies even if the new assigned value is still a constant.

For example, the script below declares a `myVar` variable using the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword. Then, it attempts to change the variable’s value with the [+=](https://www.tradingview.com/pine-script-reference/v6/#op_+=) operator, causing a compilation error:

For a variable of any [value type](https://www.tradingview.com/pine-script-docs/language/type-system/#value-types), applying the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword to the declaration prevents the script from assigning a value qualified as “input”, “simple”, or “series”. Likewise, if a [user-defined function](https://www.tradingview.com/pine-script-docs/language/user-defined-functions/) parameter of these types includes the keyword in its declaration, it accepts only “const” values.

The following script attempts to use the value of the [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) variable as the initial value of a `myVar` variable declared using the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword. However, [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) is *not compatible* with the variable, so a compilation error occurs. The value of [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) is of the type *“series float”*, because it updates from bar to bar, but the `myVar` variable requires a “const float” value:

Note that:

-   If we remove the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword from the variable declaration, the `myVar` variable automatically inherits the “series” qualifier, and no error occurs.

### [input](https://www.tradingview.com/#input)

Values qualified as “input” are established at *input time*. They are similar to “const” values, because they are available before the first script execution and never change during runtime. However, unlike “const” values, “input” values depend on user input.

All function parameters that have the “input” qualifier can accept only “input” or “const” values; they do not allow values qualified as “simple” or “series”.

Most of the built-in `input.*()` functions return values qualified as “input”. These functions create adjustable [inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/) in the script’s “Settings/Inputs” tab, enabling users to change specific values in a script without altering its source code. Each time the user changes the value of an input, the script *reloads* across all bars on the chart — from the first available bar to the most recent bar — to update its results using the specified value, as explained in the [Execution model](https://www.tradingview.com/pine-script-docs/language/execution-model/) page.

The following script requests the value of an [RSI](https://www.tradingview.com/support/solutions/43000502338-relative-strength-index-rsi/) calculated on the dataset for a specific symbol and timeframe, and then plots the result on the chart as columns. The script includes two [string inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/#string-input) that specify the context of the request, and it uses a [float input](https://www.tradingview.com/pine-script-docs/concepts/inputs/#float-input) value to set the base of the plotted columns. If the user changes any of these inputs in the “Settings/Inputs” tab, the script reloads to update its results for every bar:

Note that:

-   The [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) function’s `histbase` parameter, which sets the base of the plotted columns, has the expected type “input int” or “input float”. As such, it cannot accept “simple int/float” or “series int/float” values, because “simple” and “series” are stronger qualifiers than “input”.
-   The [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.security) function requests data from a specified dataset. Its `symbol` and `timeframe` parameters, which define the context of the request, accept “series string” values by default. Therefore, these parameters also accept “input string” values. See the [Other timeframes and data](https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/) page to learn more about `request.*()` functions.

Some built-in `chart.*` variables also hold “input” values, because these variables update at input time based on changes to the *chart*. Scripts that use these variables reload, executing across the entire dataset again, if any chart changes affect their values.

The example below uses some of these variables to display a gradient background color that incrementally changes over the chart’s visible bars. It uses [chart.left\_visible\_bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_chart.left_visible_bar_time) and [chart.right\_visible\_bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_chart.right_visible_bar_time) to get the timestamps of the leftmost and rightmost visible bars for its calculation, and it uses [chart.bg\_color](https://www.tradingview.com/pine-script-reference/v6/#var_chart.bg_color) and [chart.fg\_color](https://www.tradingview.com/pine-script-reference/v6/#var_chart.fg_color) to define the start and end colors of the gradient. If the user scrolls or zooms on the chart, or changes the chart’s background color, the script reloads to generate new results:

### [simple](https://www.tradingview.com/#simple)

Values qualified as “simple” are established at runtime, while the script executes on the *first* available bar. Similar to values qualified as “input” or “const”, “simple” values *do not change* across bars.

All variables and function parameters that have the “simple” qualifier can accept only “simple”, “input”, or “const” values; they do not allow values qualified as “series”.

Many [built-in variables](https://www.tradingview.com/pine-script-docs/language/built-ins/#built-in-variables), such as most `syminfo.*` and `timeframe.*` variables, hold “simple” values instead of “const” or “input” because they depend on information that a script can obtain only *after* it starts running on a dataset. Likewise, various [built-in function](https://www.tradingview.com/pine-script-docs/language/built-ins/#built-in-functions) parameters require values with the “simple” qualifier or a weaker one.

The following script uses [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.security) with a `calc_bars_count` argument to retrieve a limited history of daily [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) values. It determines the number of historical days in the request based on the “simple string” value of [syminfo.type](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.type). For cryptocurrency symbols, the call requests 14 days of historical data. For other symbols, it requests 10 days of data. The script compiles successfully because the `reqDays` variable holds the type “simple int”, which matches the expected type for the `calc_bars_count` parameter:

Programmers can explicitly define variables and parameters that require “simple” values, or values with a weaker qualifier, by prefixing their declaration with the [simple](https://www.tradingview.com/pine-script-reference/v6/#type_simple) keyword, followed by a [type keyword](https://www.tradingview.com/pine-script-docs/language/type-system/#types). Variables declared with this keyword can hold runtime-calculated values that do not change across bars. These variables cannot accept values qualified as “series”, even if those values remain consistent on every bar.

The script below attempts to assign the result of a [math.random()](https://www.tradingview.com/pine-script-reference/v6/#fun_math.random) call to a `rand` variable declared with the [simple](https://www.tradingview.com/pine-script-reference/v6/#type_simple) keyword, causing a compilation error. The [math.random()](https://www.tradingview.com/pine-script-reference/v6/#fun_math.random) function returns a *different value* on each call, meaning its return type is “series float”. However, the [simple](https://www.tradingview.com/pine-script-reference/v6/#type_simple) keyword forces the `rand` variable to require a “simple float”, “input float”, or “const float” value:

### [series](https://www.tradingview.com/#series)

Values qualified as “series” provide the most flexibility in a script’s calculations. These values are available at runtime, and they are the **only** values that can *change* from bar to bar.

All variables and function parameters that accept a “series” value also allow values with any other qualifier, because “series” is the *highest* qualifier in the [qualifier hierarchy](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers).

All built-in variables that store bar information — such as [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index), and [barstate.isconfirmed](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isconfirmed) — always hold “series” values. The same applies to variables that store data from internal calculations that update from bar to bar, such as [ta.vwap](https://www.tradingview.com/pine-script-reference/v6/#var_ta.vwap) and [ta.pvi](https://www.tradingview.com/pine-script-reference/v6/#var_ta.pvi).

If an expression’s result *can vary* on any execution, it automatically inherits the “series” qualifier. Similarly, even if an expression returns an unchanging result on every bar, that result is still qualified as “series” if the calculation depends on at least one “series” value.

The following script calculates highest and lowest values from a `sourceInput` series and a “const float” value over `lengthInput` bars. The `highest` and `lowest` variables automatically inherit the “series” qualifier because the [ta.highest()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.highest) and [ta.lowest()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.lowest) functions always return “series” results. These functions never return a value with a weaker qualifier, even if they calculate on a constant, because their `source` parameter is of the type “series float”:

Programmers can use the [series](https://www.tradingview.com/pine-script-reference/v6/#type_series) keyword to explicitly define variables and parameters that accept “series” values. A script cannot use a variable declared using this keyword in any part of the code that requires “simple” or weaker qualifiers, even if the variable’s assigned value never changes.

For example, the script below declares a `lengthInput` variable with the [series](https://www.tradingview.com/pine-script-reference/v6/#type_series) keyword. Then, it attempts to use the variable as the `length` argument of a [ta.ema()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.ema) function call, causing a compilation error. Although the variable’s value comes from an [integer input](https://www.tradingview.com/pine-script-docs/concepts/inputs/#integer-input), the [series](https://www.tradingview.com/pine-script-reference/v6/#type_series) keyword causes its type to become “series int” instead of “input int”. This type is not compatible with the [ta.ema()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.ema) function’s `length` parameter, because the strongest qualified type that the parameter accepts is “simple int”:

## [Types](https://www.tradingview.com/#types)

Types define the *categories* of values in a script and determine the kinds of functions and operations with which those values are compatible. Each type represents a different kind of data. The primary types available in Pine Script consist of the following:

-   Fundamental types: [int](https://www.tradingview.com/pine-script-docs/language/type-system/#int), [float](https://www.tradingview.com/pine-script-docs/language/type-system/#float), [bool](https://www.tradingview.com/pine-script-docs/language/type-system/#bool), [color](https://www.tradingview.com/pine-script-docs/language/type-system/#color), and [string](https://www.tradingview.com/pine-script-docs/language/type-system/#string)
-   [Enum types (enums)](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types)
-   Special types: [plot](https://www.tradingview.com/pine-script-docs/language/type-system/#plot-and-hline), [hline](https://www.tradingview.com/pine-script-docs/language/type-system/#plot-and-hline), [line](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types), [linefill](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types), [box](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types), [polyline](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types), [label](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types), [table](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types), [chart.point](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points), [footprint](https://www.tradingview.com/pine-script-docs/language/type-system/#footprint-and-volume_row), [volume\_row](https://www.tradingview.com/pine-script-docs/language/type-system/#footprint-and-volume_row), [array](https://www.tradingview.com/pine-script-docs/language/type-system/#collections), [matrix](https://www.tradingview.com/pine-script-docs/language/type-system/#collections), and [map](https://www.tradingview.com/pine-script-docs/language/type-system/#collections)
-   [User-defined types (UDTs)](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types)
-   [void](https://www.tradingview.com/pine-script-docs/language/type-system/#void)

Fundamental types and enum types are also known as [value types](https://www.tradingview.com/pine-script-docs/language/type-system/#value-types). Variables of these types directly hold values. Additionally, value types can inherit any [type qualifier](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers), depending on their use in the code. By contrast, special types and UDTs are [reference types](https://www.tradingview.com/pine-script-docs/language/type-system/#reference-types). Variables of these types do not store direct values; they hold *references* (sometimes referred to as *IDs*) that provide access to data stored *elsewhere* in memory. Instances of these types always inherit the “series” qualifier, regardless of how the script uses them.

Programmers can explicitly define the type of a variable, function parameter, or field by prefixing its declaration with a *type keyword* (e.g., [int](https://www.tradingview.com/pine-script-reference/v6/#type_int)) or a *type identifier* (e.g., `array<int>`). Specifying types in code is usually optional, because the compiler can automatically determine type information in most cases. However, type specification is *required* when:

-   Declaring [variables](https://www.tradingview.com/pine-script-docs/language/variable-declarations/), [user-defined function](https://www.tradingview.com/pine-script-docs/language/user-defined-functions/) parameters, or [UDT](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) fields with initial [`na` values](https://www.tradingview.com/pine-script-docs/language/type-system/#na-value).
-   Defining the parameters of exported [library functions](https://www.tradingview.com/pine-script-docs/concepts/libraries/#library-functions), or declaring exported constants.
-   Using [qualifier keywords](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers) in a variable or parameter declaration.
-   Declaring the first parameter of a [user-defined method](https://www.tradingview.com/pine-script-docs/language/methods/#user-defined-methods).

The example below calculates a moving average and detects when the [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) series crosses over the value. The script uses values of different fundamental types in its calculations. It includes the [int](https://www.tradingview.com/pine-script-reference/v6/#type_int), [float](https://www.tradingview.com/pine-script-reference/v6/#type_float), [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool), [color](https://www.tradingview.com/pine-script-reference/v6/#type_color), and [string](https://www.tradingview.com/pine-script-reference/v6/#type_string) keywords in its variable declarations to specify which type each variable accepts:

Note that:

-   The first five variables in this script *do not* require type keywords in their declarations, but including them helps promote readability. However, the `crossValue` variable *does* require a specified type in its declaration because its initial value is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

The sections below explain the different types available in Pine Script and how they work.

### [Value types](https://www.tradingview.com/#value-types)

The types covered in the following sections are *value types*. These types directly represent values, such as numbers, logical conditions, colors, or text sequences. Value types are compatible with any [type qualifier](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers), depending on their use in the code. Additionally, value types, unlike reference types, are compatible with arithmetic and logical [operators](https://www.tradingview.com/pine-script-docs/language/operators/).

#### [int](https://www.tradingview.com/#int)

Values of the “int” type represent *integers*: whole numbers *without* fractional parts.

Literal integers in a script are sequences of decimal digits without a decimal point (`.`). These literals can also include the *unary* [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) or [\-](https://www.tradingview.com/pine-script-reference/v6/#op_-) operators at the beginning of the sequence to specify their sign (positive or negative).

Below are a few examples of literal integers:

Many built-in variables hold “int” values, including [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [timenow](https://www.tradingview.com/pine-script-reference/v6/#var_timenow), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), and [strategy.wintrades](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.wintrades).

#### [float](https://www.tradingview.com/#float)

Values of the “float” type represent *floating-point* numbers. In contrast to “int” values, “float” values represent the whole *and* fractional parts of a number.

Literal floating-point values in Pine have two different formats:

-   A sequence of decimal digits that contains a decimal point (`.`) to separate the number’s whole and fractional parts. This format can include a unary [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) or [\-](https://www.tradingview.com/pine-script-reference/v6/#op_-) operator at the beginning to specify the number’s sign.
-   A number, with an *optional* decimal point, followed by `e` or `E` and an additional *whole number*. The number before *and* after `e` or `E` can include the unary [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) or [\-](https://www.tradingview.com/pine-script-reference/v6/#op_-) operator. This format represents a floating-point number in [E notation](https://en.wikipedia.org/wiki/Scientific_notation#E_notation). It translates to *“X multiplied by 10 raised to the power of Y”*, where “X” is the number before `e` or `E`, and “Y” is the number that follows. This format provides a compact way to represent very large or very small values.

Below are a few examples of floating-point literals:

The internal precision of “float” values in Pine Script is 1e-16. Floating-point values in Pine cannot precisely represent numbers with more than 16 fractional digits. However, note that [comparison operators](https://www.tradingview.com/pine-script-docs/language/operators/#comparison-operators) automatically round “float” operands to *nine* fractional digits.

Many built-in variables store “float” values, including [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [ta.vwap](https://www.tradingview.com/pine-script-reference/v6/#var_ta.vwap), and [strategy.position\_size](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.position_size).

#### [bool](https://www.tradingview.com/#bool)

Values of the “bool” type represent the [Boolean](https://en.wikipedia.org/wiki/Boolean_data_type) truth values of conditions (*true* or *false*). Scripts use these values in [conditional structures](https://www.tradingview.com/pine-script-docs/language/conditional-structures/) and expressions to trigger specific calculations in the code. All *comparison* and *logical* [operators](https://www.tradingview.com/pine-script-docs/language/operators/) return “bool” values.

There are only two possible “bool” literals in Pine Script:

In contrast to most other types, values of the “bool” type are *never* [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). Any expression or structure with the “bool” return type returns `false` instead of [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if data is *not available*.

For example, if a script uses the [history-referencing operator](https://www.tradingview.com/pine-script-docs/language/operators/#-history-referencing-operator) to retrieve the value of a “bool” variable from a previous bar that does not exist, that operation returns `false`. Likewise, an [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) statement with a return expression of the “bool” type returns `false` if none of its *local blocks* activate. By contrast, expressions and structures with other return types, excluding [void](https://www.tradingview.com/pine-script-docs/language/type-system/#void), return [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if there is no available data.

All built-in variables that represent conditions store “bool” values, including [barstate.isfirst](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isfirst), [chart.is\_heikinashi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_heikinashi), [session.ismarket](https://www.tradingview.com/pine-script-reference/v6/#var_session.ismarket), and [timeframe.isdaily](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdaily).

#### [color](https://www.tradingview.com/#color)

Values of the “color” type represent *RGB colors*, which scripts use to define the colors of chart [visuals](https://www.tradingview.com/pine-script-docs/visuals/overview/). Color literals in Pine have the format `#RRGGBB` or `#RRGGBBAA`, where:

-   Each symbol after the number sign (`#`) represents a [hexadecimal digit](https://en.wikipedia.org/wiki/Hexadecimal), which is a *numeral* from `0` to `9` or a *letter* from `A` (for 10) to `F` (for 15). Each set of *two digits* represents one of the color’s *component values*, ranging from 0 (`00`) to 255 (`FF`).
-   The `RR`, `GG`, and `BB` parts represent the color’s *red*, *green*, and *blue* components, respectively. The last pair of digits, `AA`, is optional; it specifies the color’s opacity (*alpha*). If the pair is `00`, the color is *transparent*. If `FF` or not specified, the color is *fully opaque*.
-   All letters in the literal value can be uppercase or lowercase.

Below are several examples of literal “color” values:

Pine Script also includes several built-in [color constants](https://www.tradingview.com/pine-script-docs/visuals/colors/#constant-colors), such as [color.green](https://www.tradingview.com/pine-script-reference/v6/#const_color.green), [color.orange](https://www.tradingview.com/pine-script-reference/v6/#const_color.orange), [color.red](https://www.tradingview.com/pine-script-reference/v6/#const_color.red), and [color.blue](https://www.tradingview.com/pine-script-reference/v6/#const_color.blue). Note that [color.blue](https://www.tradingview.com/pine-script-reference/v6/#const_color.blue) is the default color for [plots](https://www.tradingview.com/pine-script-docs/visuals/plots/), and it is the default value for several *color properties* of [drawing types](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types).

The `color` namespace contains functions for retrieving color components, modifying colors, and creating new colors. For instance, scripts can use [color.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.new) to define a copy of a built-in color with different transparency, or use [color.rgb()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.rgb) to create a new color with specific red, green, blue, and transparency components.

Note that the `red`, `green`, and `blue` parameters of the [color.rgb()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.rgb) function expect a number from *0 to 255*, where 0 means no intensity and 255 means maximum intensity. The `transp` parameter of [color.rgb()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.rgb) and [color.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.new) expects a value from *0 to 100*, where 0 means fully opaque and 100 means completely transparent. Both functions automatically *clamp* arguments to these ranges, and they round the specified values to *whole numbers*.

The example below creates a new “color” value with [color.rgb()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.rgb), modifies the color’s transparency based on the current day of the week with [color.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.new), and then displays the resulting color in the chart’s background:

Note that:

-   The value stored by `BASE_COLOR` is of the type “const color” because it depends on only “const” values. However, the modified color returned by [color.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.new) is of the type “series color”, because the [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek) variable used in the calculation has the “series” [qualifier](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers).

To learn more about working with colors in Pine, see the [Colors](https://www.tradingview.com/pine-script-docs/visuals/colors/) page.

#### [string](https://www.tradingview.com/#string)

Values of the “string” type contain sequences of encoded characters representing text, including letters, digits, symbols, spaces, or other Unicode characters. Scripts use strings in many ways, such as to define titles, express symbols and timeframes, create alerts and debug messages, and display text on the chart.

Literal strings in Pine Script are sequences of characters enclosed by two ASCII quotation marks (`"`) or apostrophes (`'`). For example:

Quotation marks and apostrophes are functionally similar when used as the enclosing delimiters of literal strings. A string enclosed in quotation marks can contain any number of apostrophes. Likewise, a string enclosed in apostrophes can contain any number of quotation marks. For example:

A literal string can prefix some characters with the backslash character (`\`) to *change* their meaning. For example, applying a backslash to a quotation mark or apostrophe adds that character directly into a literal string’s sequence instead of treating the character as the *end* of the string:

Applying a backslash to the `n` or `t` characters in a literal string creates *escape sequences* for multiline text or indentation respectively, which scripts can render using `plot*()` functions, [Pine Logs](https://www.tradingview.com/pine-script-docs/writing/debugging/#pine-logs), or some [drawing types](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types). For example, this string represents multiline text with a single word per line:

Scripts can use two operators, [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) and [+=](https://www.tradingview.com/pine-script-reference/v6/#op_+=), to *concatenate* (combine) two separate strings. These operators create a new string containing the first operand’s character sequence followed by the second operand’s sequence. For example:

The `str` namespace contains several built-in functions that perform string-based calculations or create new strings. For example, the script below calls [str.format()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.format) on each bar to create a *formatted string* containing representations of “float” price values, and it displays the result as multiline text in a label positioned at the bar’s [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) value:

Several built-in variables that contain symbol and timeframe information store “string” values, e.g., [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.currency](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.currency), and [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period).

For detailed information about Pine strings and the built-in `str.*()` functions, refer to the [Strings](https://www.tradingview.com/pine-script-docs/concepts/strings/) page. To learn more about displaying text from strings, see the [Text and shapes](https://www.tradingview.com/pine-script-docs/visuals/text-and-shapes/) and [Debugging](https://www.tradingview.com/pine-script-docs/writing/debugging/) pages.

#### [Enum types](https://www.tradingview.com/#enum-types)

The [enum](https://www.tradingview.com/pine-script-reference/v6/#kw_enum) keyword enables the creation of an *enum*, otherwise known as an *enumeration*, *enumerated type*, or *enum type*. An enum is a unique type that contains distinct *named fields*. These fields represent the *members* (i.e., possible values) of the enum type. Programmers can use enums to maintain strict control over the values accepted by variables, parameters, conditional expressions, [collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections), and the fields of [UDT](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) objects. Additionally, scripts can use the [input.enum()](https://www.tradingview.com/pine-script-reference/v6/#fun_input.enum) function to create enum-based dropdown [inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/) in the “Settings/Inputs” tab.

The syntax to declare an enum is as follows:

Where:

-   [export](https://www.tradingview.com/pine-script-reference/v6/#kw_export) is the optional keyword for exporting the enum from a library, enabling its use in other scripts. See the [Enum types](https://www.tradingview.com/pine-script-docs/concepts/libraries/#enum-types) section of the [Libraries](https://www.tradingview.com/pine-script-docs/concepts/libraries/) page to learn more about exporting enums.
-   `enumName` is the name of the enum type. Scripts can use the enum’s name as the *type keyword* in [variable declarations](https://www.tradingview.com/pine-script-docs/language/variable-declarations/), parameter and field declarations, and the *type templates* of collections.
-   `field_*` is the name of an enum field. The field represents a *named member* (value) of the `enumName` type. Each field must have a *unique* name that does not match the name or title of any other member in the enum. To retrieve an enum member, use *dot notation* syntax on the enum’s name (e.g., `enumName.field_1`).
-   `title_*` is a “const string” value representing the *title* of an enum member. If the enum declaration does not specify a member’s title, its title is the “string” representation of its name. The [input.enum()](https://www.tradingview.com/pine-script-reference/v6/#fun_input.enum) function displays enum member titles within a dropdown input in the “Settings/Inputs” tab. To retrieve the “string” title of an enum member, use the [str.tostring()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring) function on that member (e.g., `str.tostring(enumName.field_1)`). As with member names, each enum member’s title must be *unique*; it cannot match the name or title of another member in the same enum.

The following code block declares an enum named `maChoice`. Each field within the declaration represents a unique, constant member of the `maChoice` enum type with a distinct title:

The following script uses the [input.enum()](https://www.tradingview.com/pine-script-reference/v6/#fun_input.enum) function to create a dropdown input from our `maChoice` enum in the “Settings/Inputs” tab. The dropdown displays each field’s *title* as a possible choice. The value of `maInput` is the `maChoice` *member* corresponding to the selected title. The script compares the `maChoice` value inside a [switch](https://www.tradingview.com/pine-script-reference/v6/#kw_switch) structure to determine which `ta.*()` function it uses to calculate a moving average:

See the [Enums](https://www.tradingview.com/pine-script-docs/language/enums/) page and the [Enum input](https://www.tradingview.com/pine-script-docs/concepts/inputs/#enum-input) section of the [Inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/) page to learn more about using enums and enum inputs.

### [Reference types](https://www.tradingview.com/#reference-types)

All the types covered in the following sections are *reference types*. These types *do not* directly represent values. Instead, scripts use them to create *objects*: logical entities that store data in a distinct location. Variables of reference types hold *references*, also known as *IDs*, that identify objects in memory and enable access to their data.

In contrast to [value types](https://www.tradingview.com/pine-script-docs/language/type-system/#value-types), which support *any* [type qualifier](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers), instances of a reference type automatically inherit the “series” qualifier, because each instance is *unique*. Additionally, because reference types do not represent values, they are *not* compatible with any arithmetic or logical [operators](https://www.tradingview.com/pine-script-docs/language/operators/).

For advanced information about how these types differ from value types, see the [Value vs. reference types](https://www.tradingview.com/pine-script-docs/language/type-system/#value-vs-reference-types) section at the bottom of the page.

#### [plot and hline](https://www.tradingview.com/#plot-and-hline)

Pine Script uses the “plot” and “hline” types to display [plots](https://www.tradingview.com/pine-script-docs/visuals/plots/) and horizontal [levels](https://www.tradingview.com/pine-script-docs/visuals/levels/) on the chart. The [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) and [hline()](https://www.tradingview.com/pine-script-reference/v6/#fun_hline) functions create instances of these types. Each call to these functions returns a *reference (ID)* to a specific “plot” or “hline” instance. Scripts can assign the references returned by these functions to variables for use with the [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function, which colors the space between two displayed plots or levels.

The following example calculates two [EMAs](https://www.tradingview.com/support/solutions/43000592270-exponential-moving-average/), and then uses two [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) calls to display their values on the chart. It assigns the “plot” IDs returned by the function calls to variables, then uses those variables in a call to [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) to color the visual space between the displayed plots:

Note that:

-   Pine does *not* include type keywords for specifying variables of the “plot” or “hline” type. Variables of these types never hold [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), so Pine can always determine their type information automatically.
-   A single [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function call cannot use both a “plot” and “hline” ID. The function requires two IDs of the *same type*.

In addition to displaying the complete history of “series” values on the chart, “plot” objects enable *indicator-on-indicator* functionality. Scripts can access values from *another* script’s plots for their calculations by using the [input.source()](https://www.tradingview.com/pine-script-reference/v6/#fun_input.source) function. See the [Source input](https://www.tradingview.com/pine-script-docs/concepts/inputs/#source-input) section of the [Inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/) page to learn more.

#### [Drawing types](https://www.tradingview.com/#drawing-types)

Pine’s drawing types serve as structures for creating *drawing objects*, which scripts use to display custom chart [visuals](https://www.tradingview.com/pine-script-docs/visuals/overview/). The available drawing types are [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), and [table](https://www.tradingview.com/pine-script-reference/v6/#type_table).

Each drawing type has an associated *namespace* with the *same name*. This namespace contains all the available built-ins for creating and managing drawing objects. For example, the `label` namespace contains all the built-in functions and variables for creating and managing [labels](https://www.tradingview.com/pine-script-docs/visuals/text-and-shapes/#labels). To create new instances of any drawing type, scripts can use the following `*.new()` functions from each type’s namespace: [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new), [linefill.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_linefill.new), [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new), [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new), [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new), and [table.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_table.new).

Each of these `*.new()` functions creates a new drawing object on every call, and it returns the *ID (reference)* of that specific object. The other functions in the type’s namespace require this ID to access and delete, copy, or modify the drawing. For example, a script can use the ID returned by [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) later to delete the underlying [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) object with [line.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.delete), copy the object with [line.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.copy), or update the drawing’s color with [line.set\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_color).

For detailed information about lines, boxes, and polylines, see the [Lines and boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/) page. To learn more about tables and labels, see the [Tables](https://www.tradingview.com/pine-script-docs/visuals/tables/) page and the [Labels](https://www.tradingview.com/pine-script-docs/visuals/text-and-shapes/#labels) section of the [Text and shapes](https://www.tradingview.com/pine-script-docs/visuals/text-and-shapes/) page.

#### [Chart points](https://www.tradingview.com/#chart-points)

The [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) type is a special type that scripts use to generate *chart points*. Chart points are objects that contain *chart coordinates*. Scripts use information from these objects to position [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes), [polylines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#polylines), and [labels](https://www.tradingview.com/pine-script-docs/visuals/text-and-shapes/#labels) on the chart.

Objects of the [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) type contain three *fields*: `time`, `index`, and `price`. The `time` and `index` fields both represent horizontal locations (*x-coordinates*). The `price` field represents the vertical location (*y-coordinate*). Whether a drawing instance uses the `time` or `index` field from a chart point as an x-coordinate depends on the drawing’s `xloc` property. By default, drawings use the `index` field from a chart point and *ignore* the `time` field.

Multiple functions in the `chart.point` *namespace* create chart points:

-   The [chart.point.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.new) function creates a new chart point containing specified `time`, `index`, and `price` values.
-   The [chart.point.now()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.now) function creates a chart point with a specified `price` value. The object’s `time` and `index` field automatically contain the [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) and [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index) values from the bar on which the function call occurs.
-   The [chart.point.from\_index()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.from_index) function creates a chart point with only specified `price` and `index` values. The `time` field of the created object is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). Therefore, all chart points from this function are intended for use with drawings whose `xloc` property is [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index).
-   The [chart.point.from\_time()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.from_time) function creates a chart point with only specified `price` and `time` values. The `index` field of the created object is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). Therefore, all chart points from this function are intended for use with drawings whose `xloc` property is [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time).
-   The [chart.point.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.copy) function creates a new chart point with the *same* `time`, `index`, and `price` values as the one referenced by the specified `id` argument.

The following script draws a new line from the previous bar’s [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) value to the current bar’s [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) value on each execution. It also displays labels at both points of the line. The script sets the coordinates of the [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) and [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) drawings using data from chart points created by the [chart.point.from\_index()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.from_index) and [chart.point.now()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.now) functions:

Refer to the [Lines and boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/) page for additional examples of using chart points.

#### [footprint and volume\_row](https://www.tradingview.com/#footprint-and-volume_row)

The [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) and [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) types are special data types that scripts use when requesting [volume footprint](https://www.tradingview.com/support/solutions/43000726164-volume-footprint-charts-a-complete-guide/) information with the [request.footprint()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.footprint) function. An object of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) type stores the available volume footprint data for a specific bar. A [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object stores the data for an *individual row* within a bar’s volume footprint.

The only way to create objects of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) type is by calling the [request.footprint()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.footprint) function. A call to the function returns either the *reference (ID)* of a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object that contains the retrieved volume footprint data for the current bar, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if no footprint data is available.

Scripts can use [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) IDs in calls to the functions from the `footprint` *namespace* to retrieve the calculated volume footprint data. Each function has an `id` parameter that requires a non-na ID of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) type.

Some of the available `footprint.*()` functions return values representing overall metrics from a specific bar’s volume footprint:

-   The [footprint.buy\_volume()](https://www.tradingview.com/pine-script-reference/v6/#fun_footprint.buy_volume) function calculates the total “buy” volume for the volume footprint.
-   The [footprint.sell\_volume()](https://www.tradingview.com/pine-script-reference/v6/#fun_footprint.sell_volume) function calculates the total “sell” volume for the volume footprint.
-   The [footprint.total\_volume()](https://www.tradingview.com/pine-script-reference/v6/#fun_footprint.total_volume) function calculates the sum of the footprint’s total “buy” volume and total “sell” volume.
-   The [footprint.delta()](https://www.tradingview.com/pine-script-reference/v6/#fun_footprint.delta) function calculates the volume footprint’s overall volume delta. The value represents the difference between the footprint’s total “buy” volume and total “sell” volume. A positive value indicates that the total “buy” volume is greater than the total “sell” volume, and a negative value indicates the opposite.

The other `footprint.*()` functions retrieve the *IDs* of [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) objects that contain data for individual rows in the volume footprint represented by a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object:

-   The [footprint.poc()](https://www.tradingview.com/pine-script-reference/v6/#fun_footprint.poc) function finds the *Point of Control (POC)* row of the volume footprint and returns the ID of a [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object containing data for that row. The POC is the footprint row that has the largest total volume.
-   The [footprint.vah()](https://www.tradingview.com/pine-script-reference/v6/#fun_footprint.vah) function finds the *Value Area High (VAH)* row of the volume footprint and returns a [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) ID for that row. The VAH row is the highest one in the footprint’s *Value Area*.
-   The [footprint.val()](https://www.tradingview.com/pine-script-reference/v6/#fun_footprint.val) function finds the *Value Area Low (VAL)* row of the volume footprint and returns a [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) ID for that row. The VAL row is the lowest one in the footprint’s Value Area.
-   The [footprint.get\_row\_by\_price()](https://www.tradingview.com/pine-script-reference/v6/#fun_footprint.get_row_by_price) function searches the volume footprint to find the row whose price range includes a specified price level. If the price belongs to one of the footprint’s rows, the function returns the ID of the [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object that contains the data for that row. If the price level does *not* belong to any row in the footprint, the function returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).
-   The [footprint.rows()](https://www.tradingview.com/pine-script-reference/v6/#fun_footprint.rows) function creates an [array](https://www.tradingview.com/pine-script-docs/language/arrays/) that contains the [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) IDs for *every row* within the volume footprint, sorted in *ascending order* by the rows’ price levels. The first element refers to the [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object for the *lowest* row, and the last refers to the one for the *highest* row. The array’s *type identifier* is `array<volume_row>`. See the [Collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) section below to learn more about collection type identifiers.

The only way to access objects of the [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) type is by calling any of the above functions using a valid [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) ID. Scripts can retrieve data from objects of this type for detailed footprint analysis by using their IDs in calls to the functions in the `volume_row` *namespace*. Each function has an `id` parameter that requires a non-na ID of the [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) type:

-   The [volume\_row.up\_price()](https://www.tradingview.com/pine-script-reference/v6/#fun_volume_row.up_price) function returns the upper price level of the footprint row.
-   The [volume\_row.down\_price()](https://www.tradingview.com/pine-script-reference/v6/#fun_volume_row.down_price) function returns the lower price level of the footprint row.
-   The [volume\_row.buy\_volume()](https://www.tradingview.com/pine-script-reference/v6/#fun_volume_row.buy_volume) function calculates the total “buy” volume for the footprint row.
-   The [volume\_row.sell\_volume()](https://www.tradingview.com/pine-script-reference/v6/#fun_volume_row.sell_volume) function calculates the total “sell” volume for the footprint row.
-   The [volume\_row.total\_volume()](https://www.tradingview.com/pine-script-reference/v6/#fun_volume_row.total_volume) function calculates the sum of the footprint row’s total “buy” volume and total “sell” volume.
-   The [volume\_row.delta()](https://www.tradingview.com/pine-script-reference/v6/#fun_volume_row.delta) function calculates the volume delta for the footprint row. The value represents the difference between the row’s “buy” volume and “sell” volume. A positive value indicates that the row’s “buy” volume exceeds its “sell” volume, and a negative value indicates the opposite.
-   The [volume\_row.has\_buy\_imbalance()](https://www.tradingview.com/pine-script-reference/v6/#fun_volume_row.has_buy_imbalance) function checks whether the footprint row has a *buy imbalance*, based on the `imbalance_percent` argument of the original [request.footprint()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.footprint) call. It returns `true` if the row’s “buy” volume exceeds the “sell” volume of the row *below* it by the specified percentage, and `false` otherwise.
-   The [volume\_row.has\_sell\_imbalance()](https://www.tradingview.com/pine-script-reference/v6/#fun_volume_row.has_sell_imbalance) function checks whether the footprint row has a *sell imbalance*, based on the `imbalance_percent` argument of the original [request.footprint()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.footprint) call. It returns `true` if the row’s “sell” volume exceeds the “buy” volume of the row *above* it by the specified percentage, and `false` otherwise.

See the [`request.footprint()`](https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/#requestfootprint) section of the [Other timeframes and data](https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/) page for more information about footprint requests, and for examples that demonstrate how to use the `footprint.*()` and `volume_row.*()` functions to retrieve footprint data.

To learn more about volume footprints and how they work, refer to the [Volume footprint charts](https://www.tradingview.com/support/solutions/43000726164-volume-footprint-charts-a-complete-guide/) article in our Help Center.

#### [Collections](https://www.tradingview.com/#collections)

Pine Script *collections* ([arrays](https://www.tradingview.com/pine-script-docs/language/arrays/), [matrices](https://www.tradingview.com/pine-script-docs/language/matrices/), and [maps](https://www.tradingview.com/pine-script-docs/language/maps/)) are objects that store values or the *IDs (references)* of other objects as *elements*. Collection types enable scripts to group multiple values or IDs in a single location and perform advanced calculations. Arrays and matrices contain elements of *one* specific type. Maps can contain data of *two* types: one type for the *keys*, and another for the corresponding *value elements*. The `array`, `matrix`, and `map` *namespaces* include all the built-in functions for creating and managing collections.

A collection’s *type identifier* consists of two parts: a *keyword* defining the collection’s *category* ([array](https://www.tradingview.com/pine-script-reference/v6/#type_array), [matrix](https://www.tradingview.com/pine-script-reference/v6/#type_matrix), or [map](https://www.tradingview.com/pine-script-reference/v6/#type_map)), and a *type template* specifying the *types of elements* that the collection stores. The type template for array or matrix types consists of a single type keyword enclosed in angle brackets (e.g., `<int>` for a collection of “int” values). The type template for a map type consists of *two* comma-separated keywords surrounded by angle brackets (e.g., `<string, int>` for a map of “string” keys and “int” values).

Below, we list some examples of collection type identifiers and the types that they represent:

-   `array<int>` — an array type for storing “int” values.
-   `array<label>` — an array type for storing [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) IDs.
-   `array<myUDT>` — an array type for storing references to objects of a `myUDT` [user-defined type](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types).
-   `matrix<float>` — a matrix type for storing “float” values.
-   `matrix<line>` — a matrix type for storing [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) IDs.
-   `map<string, float>` — a map type for storing key-value pairs with “string” keys and “float” value elements.
-   `map<int, myUDT>` — a map type for storing “int” values as keys, and references to `myUDT` objects as value elements.

Scripts also use type templates in the `*.new*()` functions that create new collections. For example, a call to `array.new<int>()` creates an array that stores “int” values, and a call to `map.new<int, color>()` creates a map that stores “int” keys and corresponding “color” values.

Programmers can explicitly define variables, parameters, and fields that accept references to objects of specific collection types by using the type identifier as the *type keyword* in the declaration. The following code snippet declares variables that hold references to collections of the type `array<int>`, `array<float>`, and `matrix<float>`:

Scripts can construct collections and type templates for most available types, including:

-   All [value types](https://www.tradingview.com/pine-script-docs/language/type-system/#value-types): [int](https://www.tradingview.com/pine-script-reference/v6/#type_int), [float](https://www.tradingview.com/pine-script-reference/v6/#type_float), [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool), [color](https://www.tradingview.com/pine-script-reference/v6/#type_color), [string](https://www.tradingview.com/pine-script-reference/v6/#type_string), and [enum types](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types).
-   The following *special types*: [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point), [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint), and [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row).
-   [User-defined types (UDTs)](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types).

Note that maps can use any of these types as value elements, but they can store only *value types* as *keys*. See the [Maps](https://www.tradingview.com/pine-script-docs/language/maps/) page to learn more.

Collections *cannot* store elements of any of the following types:

-   The *unique types* for specific built-ins, such as “plot\_style”, “plot\_display”, and “barmerge\_gaps”.
-   The “plot” or “hline” type.
-   Any collection type.

#### [User-defined types](https://www.tradingview.com/#user-defined-types)

The [type](https://www.tradingview.com/pine-script-reference/v6/#kw_type) keyword enables the creation of *user-defined types (UDTs)*. UDTs are composite types; they can contain an arbitrary number of *fields* that can be of *any* supported type, including [collection types](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) and other user-defined types. Scripts use UDTs to create [custom objects](https://www.tradingview.com/pine-script-docs/language/objects/) that can store multiple types of data in a single location.

The syntax to declare a user-defined type is as follows:

Where:

-   [export](https://www.tradingview.com/pine-script-reference/v6/#kw_export) is the optional keyword for exporting the UDT from a *library*, enabling its use in other scripts. See the [User-defined types and objects](https://www.tradingview.com/pine-script-docs/concepts/libraries/#user-defined-types-and-objects) section of the [Libraries](https://www.tradingview.com/pine-script-docs/concepts/libraries/) page to learn more.
-   `UDT_identifier` is the *name* of the user-defined type.
-   `field_type` is a type keyword or identifier, which defines the field’s type.
-   `field_name` is the name of the field.
-   `value` is an optional *default value* for the field. Each time that the script creates a new instance of the UDT, it initializes the field with the specified value. If not specified, the field’s default value is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), or `false` if the field’s type is “bool”. Note that the default value *cannot* be the result of a function call or any other expression; only a *literal value* or a compatible *built-in variable* is allowed.

The following example declares a UDT named `pivotPoint`. The type contains two fields for storing pivot data: `pivotTime` and `priceLevel`. The `pivotTime` field is of the type “int”, and `priceLevel` is of the type “float”:

User-defined types can contain fields for referencing other UDT objects. Additionally, UDTs support *type recursion*, meaning a UDT can include fields for referencing objects of the *same* UDT. Below, we added a `nextPivot` field to our `pivotPoint` type. Objects of this version of the UDT can store a *reference (ID)* to a separate object of the same `pivotPoint` type in this field:

Every user-defined type includes built-in `*.new()` and `*.copy()` functions for creating objects or copying existing ones. Both functions construct a new object on every call and return that object’s ID. For example, `pivotPoint.new()` creates a new instance of our `pivotPoint` type and returns its ID for use in other parts of the script.

To learn more about objects of UDTs and how to use them, see the [Objects](https://www.tradingview.com/pine-script-docs/language/objects/) page.

### [void](https://www.tradingview.com/#void)

Pine Script includes some [built-in functions](https://www.tradingview.com/pine-script-docs/language/built-ins/#built-in-functions) that produce *side effects* — such as creating triggers for [alerts](https://www.tradingview.com/pine-script-docs/concepts/alerts/), generating chart [visuals](https://www.tradingview.com/pine-script-docs/visuals/overview/), or modifying [collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) — *without* returning any value or reference. The return type of these functions is **“void”**, which represents the *absence* of usable data. The “void” type applies to every function that performs actions without returning anything that the script can use elsewhere in the code.

For example, [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) performs an action (plots shapes on the chart), but it does *not* return a usable ID like the [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) function does. Therefore, its return type is “void”. Another example is the [alert()](https://www.tradingview.com/pine-script-reference/v6/#fun_alert) function. The function creates an alert trigger without returning any data that the script can use elsewhere, so it also has the “void” return type.

Because “void” represents the absence of usable data, scripts *cannot* call functions that return “void” in other calculations or assign their results to variables. Additionally, there is no available keyword to specify that an expression returns the “void” type.

## [​`na`​ value](https://www.tradingview.com/#na-value)

Pine Script includes a special value called [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), which is an abbreviation for *“not available”*. Scripts use [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) to represent an *undefined* value or reference. It is similar to `null` in Java or `NONE` in Python.

Pine can automatically *cast* [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values to almost any type. The type assigned to an [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) value depends on how the code uses it. However, in some cases, more than one type might be valid for a piece of code that includes [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), and the compiler cannot determine which type to assign in those cases.

For example, this line of code declares a `myVar` variable with an initial value of [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). This line causes a *compilation error*, because the type of data the variable might hold later is *uncertain*. It might store a “float” value for plotting, a “string” value for setting text in a label, or maybe even a *reference* to a [drawing object](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types):

To resolve this error, we must explicitly define the variable’s type in the code. For instance, if the `myVar` variable will store “float” values, we can prefix the variable with the [float](https://www.tradingview.com/pine-script-reference/v6/#type_float) keyword to specify its type as “float”:

Alternatively, we can use the [float()](https://www.tradingview.com/pine-script-reference/v6/#fun_float) function to explicitly cast the [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) value’s type to “float”, causing the variable to automatically inherit the “float” type:

Scripts can test whether the result from a variable or expression is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) by using the [na()](https://www.tradingview.com/pine-script-reference/v6/#fun_na) function. The function returns `true` if the value or reference is *undefined*. Otherwise, it returns `false`. For example, the following [ternary operation](https://www.tradingview.com/pine-script-docs/language/operators/#-ternary-operator) returns 0 if the value of `myVar` is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), or [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) if the value is defined:

It is crucial to note that scripts **cannot** directly *compare* values to [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), because by definition, [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values are undefined. The [\==](https://www.tradingview.com/pine-script-reference/v6/#op_==), [!=](https://www.tradingview.com/pine-script-reference/v6/#op_!=) operators, and all other [comparison operators](https://www.tradingview.com/pine-script-docs/language/operators/#comparison-operators) always return `false` if at least one of the operands is a variable with an [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) value. Therefore, [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) comparisons can cause *unexpected results*. Additionally, if a script attempts to use [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) directly as an operand in any comparison operation, it causes a *compilation error*. For example:

Best practices often involve *replacing* occurrences of undefined values in the code to prevent them from propagating in a script’s calculations. There are three ways to replace [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values with defined values in a script’s calculations, depending on the type:

-   For the “int”, “float”, and “color” types, scripts can use the [nz()](https://www.tradingview.com/pine-script-reference/v6/#fun_nz) function to replace [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values with a type-specific default value (`0` for “int”, `0.0` for “float”, or `#00000000` for “color”) or a specified replacement.
-   Alternatively, scripts can use the [fixnan()](https://www.tradingview.com/pine-script-reference/v6/#fun_fixnan) function to replace [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values of the above types in a series with the latest non-na value from that series’ history.
-   For other types such as “string”, scripts can test for an undefined value using the [na()](https://www.tradingview.com/pine-script-reference/v6/#fun_na) function and replace it if the function returns `true`.

The following line of code uses the [nz()](https://www.tradingview.com/pine-script-reference/v6/#fun_nz) function to replace the value of `close[1]` with the current bar’s [open](https://www.tradingview.com/pine-script-reference/v6/#var_open) value if the expression’s result is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). This logic prevents the code from returning [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) on the first bar, where there is *no* previous [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) value for the [\[\]](https://www.tradingview.com/pine-script-reference/v6/#op_%5B%5D) operator to access:

Replacing [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values to avoid unintended results is especially helpful when a calculation involves data that can *persist* across bars.

For example, the script below declares a global `allTimeHigh` variable using the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword, meaning the variable is initialized only on the first bar and persists on all subsequent bars. On each bar, the script updates the variable with the result of a [math.max()](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max) call that returns the maximum between the current `allTimeHigh` and [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) values, then plots the result.

This script plots [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) instead of the chart’s all-time high on every bar. The `allTimeHigh` variable has an initial value of [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), and the [math.max()](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max) function *cannot* compare [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) to the current value of [high](https://www.tradingview.com/pine-script-reference/v6/#var_high). Therefore, the function call consistently returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na):

To fix this script’s behavior and enable it to calculate the chart’s all-time high as intended, we must stop the script from passing an [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) value to the [math.max()](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max) call. In the version below, we included the expression `nz(allTimeHigh, high)` as the first argument in the function call. Now, on any execution where the `allTimeHigh` value is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), the script replaces it with the value of [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), preventing [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values from persisting in the calculation:

Note that:

-   An alternative way to fix this script’s behavior is to initialize the `allTimeHigh` variable using the value of [high](https://www.tradingview.com/pine-script-reference/v6/#var_high). The fix works in this case because the script does not use [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) later in its calculations.

## [Type casting](https://www.tradingview.com/#type-casting)

Pine Script can convert (cast) values of one type to another type either by using specific functions, or automatically.

The *automatic* type-casting process can cast “int” values to the “float” type when necessary. All variables, function parameters, fields, and expressions that allow the “float” type can also accept “int” values, because any integer is equivalent to a floating-point number with its fractional part set to 0. If a script assigns an “int” value to a variable, function parameter, or field declared with the [float](https://www.tradingview.com/pine-script-reference/v6/#type_float) keyword, the assigned value’s type automatically changes to “float”. Likewise, Pine converts “int” values to “float” in arithmetic or comparison [operations](https://www.tradingview.com/pine-script-docs/language/operators/) that include a “float” operand.

For example, the following line of code uses the addition operator [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) with “int” and “float” operands. Pine automatically casts the “int” value to the “float” type before performing the addition operation, and thus the expression returns a “float” result:

Sometimes, a script must cast data of one type to another. Scripts can cast [`na` values](https://www.tradingview.com/pine-script-docs/language/type-system/#na-value), or numeric values, to specific types by using the following *type-casting functions*: [int()](https://www.tradingview.com/pine-script-reference/v6/#fun_int), [float()](https://www.tradingview.com/pine-script-reference/v6/#fun_float), [bool()](https://www.tradingview.com/pine-script-reference/v6/#fun_bool), [color()](https://www.tradingview.com/pine-script-reference/v6/#fun_color), [string()](https://www.tradingview.com/pine-script-reference/v6/#fun_string), [line()](https://www.tradingview.com/pine-script-reference/v6/#fun_line), [linefill()](https://www.tradingview.com/pine-script-reference/v6/#fun_linefill), [label()](https://www.tradingview.com/pine-script-reference/v6/#fun_label), [box()](https://www.tradingview.com/pine-script-reference/v6/#fun_box), and [table()](https://www.tradingview.com/pine-script-reference/v6/#fun_table).

For example, the script below declares a `LENGTH` variable of the “const float” type, then attempts to use that variable as the `length` argument of a [ta.sma()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.sma) function call:

The above code causes the following compilation error:

This error tells us that the code uses a “float” value where an “int” value is required. There is no automatic rule to cast “float” to “int”, so we must resolve the error manually. In this version of the code, we used the [int()](https://www.tradingview.com/pine-script-reference/v6/#fun_int) function to cast the “float” value of the `LENGTH` variable to the “int” type in the [ta.sma()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.sma) call. Now, the script compiles successfully:

Note that:

-   The [int()](https://www.tradingview.com/pine-script-reference/v6/#fun_int) function removes all fractional information from a “float” value *without* rounding. For instance, a call such as `int(10.5)` returns a value of 10, not 11. To round a “float” value to the nearest whole number before converting it to “int”, use [math.round()](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round).

For most available types, explicit type casting is useful when defining variables that have initial [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values or references, as explained in the previous section, [`na` value](https://www.tradingview.com/pine-script-docs/language/type-system/#na-value).

For example, a script can declare a variable that holds an [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) reference of the [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) type in either of the following, equivalent ways:

## [Tuples](https://www.tradingview.com/#tuples)

A *tuple* is a *comma-separated list* of expressions enclosed in square brackets (e.g., `[expr1, expr2, expr3]`). If a structure that creates a local scope, such as a function, [method](https://www.tradingview.com/pine-script-docs/language/methods/), [conditional structure](https://www.tradingview.com/pine-script-docs/language/conditional-structures/), or [loop](https://www.tradingview.com/pine-script-docs/language/loops/), returns more than one value, the code lists those values in the form of a tuple.

For example, the following [user-defined function](https://www.tradingview.com/pine-script-docs/language/user-defined-functions/) returns a tuple containing two values. The first item in the tuple is the sum of the function’s `a` and `b` arguments, and the second is the product of those two values:

When calling this function later in the code, the script must use a [tuple declaration](https://www.tradingview.com/pine-script-docs/language/variable-declarations/#tuple-declarations) containing one new variable for each value returned by the function to use its data. For example, the `hlSum` and `hlProduct` variables in the following tuple declaration hold the `sum` and `product` values returned by a `calcSumAndProduct()` call:

Note that:

-   In contrast to individual [variable declarations](https://www.tradingview.com/pine-script-docs/language/variable-declarations/), tuple declarations *do not* support [type keywords](https://www.tradingview.com/pine-script-docs/language/type-system/#types). The compiler automatically determines the type of each variable in a declared tuple.

If a script’s calculations do not require *all* the values returned by a function or structure, programmers can [use an underscore](https://www.tradingview.com/pine-script-docs/language/variable-declarations/#using-an-underscore-_-as-an-identifier) as the *identifier* for one or more returned items in the tuple declaration. If a variable’s identifier is an underscore, that variable is not usable elsewhere in the code, such as in comparisons or arithmetic expressions.

For example, if we do not require the `product` value returned by our `calcSumAndProduct()` function, we can replace the `hlProduct` variable with `_` in our declared tuple:

In the above examples, the resulting tuple contains two items of the same type (“float”). However, Pine does not restrict tuples to only one type; a single tuple can contain multiple items of *different types*. For example, the custom `chartInfo()` function below returns a five-item tuple containing “int”, “float”, “bool”, “color”, and “string” values:

Scripts can also pass tuples to the `expression` parameter of `request.*()` functions, enabling them to retrieve *multiple* series from a single function call. A single call to [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.security) or another `request.*()` function that requests a tuple of data still counts as *one* data request, not multiple. See the [Other timeframes and data](https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/) page to learn more about `request.*()` functions and the data that they can retrieve.

The following code snippet defines a `roundedOHLC()` function that returns a tuple of OHLC prices rounded to the nearest values that are divisible by the symbol’s minimum tick size. We use this function as the `expression` argument in a [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.security) call to retrieve a tuple containing the symbol’s rounded price values on the “1D” timeframe:

An alternative way to perform the same request is to pass the tuple of rounded values *directly* to the `expression` parameter of the [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.security) call. For example:

Note that:

-   Only the `request.*()` functions that have an `expression` parameter and the `input.*()` functions that include an `options` parameter support this argument format. No other functions can use tuples as arguments.

Conditional structures and loops can use tuples as their return expressions, enabling them to return multiple values at once after the script exits their scopes. For example, the [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) statement below returns a two-item tuple from one of its local blocks:

The following [switch](https://www.tradingview.com/pine-script-reference/v6/#kw_switch) statement is equivalent to the above [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) statement:

It’s crucial to emphasize that only the *local scopes* of functions, conditional structures, or loops can return tuples. In contrast to [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) and [switch](https://www.tradingview.com/pine-script-reference/v6/#kw_switch) statements, [ternary operations](https://www.tradingview.com/pine-script-docs/language/operators/#-ternary-operator) are **not** conditional structures; they are *expressions* that *do not* create local scopes. Therefore, they cannot return tuples.

For example, this line of code attempts to return a tuple from a ternary operation, causing a *compilation error*:

Although all items in a tuple do not have to be of the same *type*, it’s important to note that every item inherits the **same** [type qualifier](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers). All items within a tuple *returned* by a local scope inherit either the “simple” or “series” qualifier, depending on the structure and the items’ types. Therefore, because “series” is the stronger qualifier, all other items in the returned tuple automatically inherit the “series” qualifier if at least one item is qualified as “series”.

For example, the script below defines a `getParameters()` function that returns a two-item tuple. The script attempts to use the values returned by the function as arguments in a [ta.ema()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.ema) function call, causing a compilation error. The [ta.ema()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.ema) function requires a `length` argument of the type “simple int”, but the `len` variable’s type is *“series int”*. The value assigned to `len` automatically inherits the “series” qualifier because the `source` argument of the `getParameters()` call is of the type “series float”:

## [Value vs. reference types](https://www.tradingview.com/#value-vs-reference-types)

Every type in Pine Script, excluding [void](https://www.tradingview.com/pine-script-docs/language/type-system/#void), is either a [value type](https://www.tradingview.com/pine-script-docs/language/type-system/#value-types) or a [reference type](https://www.tradingview.com/pine-script-docs/language/type-system/#types).

All [fundamental types](https://www.tradingview.com/pine-script-docs/language/type-system/#types), [enum types](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types), and the *unique types* for specific function parameters are *value types*. These types directly *represent* values, which scripts can use in arithmetic, comparison, or logical [operations](https://www.tradingview.com/pine-script-docs/language/operators/). Variables of these types store values. Likewise, expressions that return these types return values. Values can become available at compile time, input time, or runtime. Therefore, they can inherit *any* [type qualifier](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers), depending on their use in the code.

By contrast, [user-defined types (UDTs)](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) and *special types* — including [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill), [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point), and [collection types](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) — are *reference types*. These types serve as structures for creating *objects*. An object is **not** a value; it is a logical entity that stores data in a distinct memory location. Each separate object has a unique associated *reference*, similar to a pointer, which identifies the object in memory and enables the script to access its data. Variables of reference types hold these object references; they **do not** store objects directly.

Scripts create objects exclusively at *runtime*, using the available constructor functions from the type’s namespace (e.g., [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new)). Every call to these functions creates a *new object* with a *unique reference*. Therefore, unlike value types, reference types automatically inherit the “series” qualifier; they never inherit *weaker* qualifiers such as “simple” or “const”.

For example, the following script declares a `myLabel` variable and assigns it the result of a [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) function call with constant `x` and `y` arguments on the first bar. Although the script calls [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) only *once*, with “const” arguments, the variable’s type is *“series label”*. The type is **not** “const label”, because every call to the function returns a new, unique [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) reference, which no other call can reproduce:

Note that:

-   The script creates a label only on the first bar because the variable that stores its reference is declared in the *global scope* using the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword. See the [Declaration modes](https://www.tradingview.com/pine-script-docs/language/variable-declarations/#declaration-modes) section of the [Variable declarations](https://www.tradingview.com/pine-script-docs/language/variable-declarations/) page to learn more.

### [Modifying variables vs. objects](https://www.tradingview.com/#modifying-variables-vs-objects)

Each variable of a [value type](https://www.tradingview.com/pine-script-docs/language/type-system/#value-types) holds an independent value, and the only way to modify that variable’s data is by using the reassignment or compound assignment [operators](https://www.tradingview.com/pine-script-docs/language/operators/). Each use of these operators directly overwrites the stored value, thus removing it from the current execution.

Scripts can also modify variables of [reference types](https://www.tradingview.com/pine-script-docs/language/type-system/#reference-types) with the [:=](https://www.tradingview.com/pine-script-reference/v6/#op_:=) operator, but not a compound assignment operator such as [+=](https://www.tradingview.com/pine-script-reference/v6/#op_+=), because object references are *not compatible* with arithmetic or logical operations. However, it’s crucial to note that reassigning a variable of a reference type *does not* directly affect any object; it only assigns *another reference* to that variable. The object referenced before the operation *can* remain in memory and affect the script’s results, depending on the type and the script’s logic.

To understand this distinction, consider the following script, which uses a variable to store [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) references on the last historical bar. First, the script initializes the `myLabel` variable with the result of one [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) call. Then, it uses the [:=](https://www.tradingview.com/pine-script-reference/v6/#op_:=) operator to assign the variable the result of a *second* [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) call. Reassigning the `myLabel` variable only changes the variable’s stored reference; it *does not* overwrite the *first* [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) object. The first label *still exists* in memory. Consequently, this script displays *two* separate drawings:

Note that:

-   Objects remain in memory until a script no longer uses them. For [drawing types](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types), the runtime system automatically maintains a limited number of active objects. It begins deleting those objects, starting with the oldest ones, only if a script reaches its *drawing limit* (e.g., ~50 labels by default).
-   A script can also explicitly delete objects of drawing types by using the built-in `*.delete()` functions, such as [label.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.delete). For example, if we add the call `label.delete(myLabel)` before the final line in the code above, the script removes the first label before assigning the second label’s reference to the `myLabel` variable.

Because objects are not values, but entities that store data separately, scripts do not modify their data by reassigning the variables that reference them. To access or modify an object’s data, programmers must do either of the following, depending on the type:

-   Use the built-in *getter* and *setter* functions available for most special types. For example, [label.get\_x()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.get_x) retrieves the `x` value from a [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) object, and [label.set\_x()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_x) updates a label’s `x` value.
-   Use *dot notation* syntax on a variable of a [UDT](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) or the [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) type to access the object’s *field*. Then, to change the field’s assigned data, use a reassignment or compound assignment operator after the syntax. For example, `myObj.price` retrieves the `price` field of the object referenced by the `myObj` variable, and `myObj.price := 10` sets that field’s value to 10.

The example below creates a [chart point](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) and a [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) instance on the first bar, and then modifies the two objects on every bar. With each execution, the script updates the `price` (“float”) and `index` (“int”) fields of the chart point, then uses its reference in a [label.set\_point()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_point) call to change the label’s coordinates. Lastly, the script uses [label.get\_y()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.get_y) to get the label’s `y` value (“float”), then uses a plot to display the value:

Note that:

-   The [label.set\_point()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_point) call in this example uses the `index` field of the chart point to set the label’s `x` value, and it uses the `price` field to set the `y` value. It does not use the `time` field from the chart point for the `x` value, because the default `xloc` property for labels is [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index).

#### [Modifying global data in local scopes](https://www.tradingview.com/#modifying-global-data-in-local-scopes)

Every script has one *global* [scope](https://www.tradingview.com/pine-script-docs/faq/programming/#what-does-scope-mean), and it includes zero or more *local* scopes from any [conditional structures](https://www.tradingview.com/pine-script-docs/language/conditional-structures/), [loops](https://www.tradingview.com/pine-script-docs/language/loops/), [user-defined functions](https://www.tradingview.com/pine-script-docs/language/user-defined-functions/) or [methods](https://www.tradingview.com/pine-script-docs/language/methods/#user-defined-methods), or other structures. Most structures that create local scopes can access and use any global variables declared above them in the source code, because a script’s local scopes *embed* into the global scope.

Conditional structures and loops defined in the global scope, as well as the nested structures within them, can also contain [reassignment](https://www.tradingview.com/pine-script-docs/language/operators/#-reassignment-operator) or [compound assignment](https://www.tradingview.com/pine-script-docs/language/operators/#compound-assignment-operators) operations that modify global variables. In other words, either of these structures can directly change the data associated with global variables of value types and reference types.

For example, the script below declares a persistent “int” variable named `counter` in the global scope. Then, it uses the [+=](https://www.tradingview.com/pine-script-reference/v6/#op_+=) and [:=](https://www.tradingview.com/pine-script-reference/v6/#op_:=) operators inside nested [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) statements to update the variable’s assigned value based on cyclic occurrences of a pseudorandom condition:

By contrast, user-defined functions and methods *cannot* use the reassignment or compound assignment operators on global variables, because variables declared outside a [function scope](https://www.tradingview.com/pine-script-docs/language/user-defined-functions/#function-scopes) cannot accept *different* values *or* references during the execution of a *function call*. Consequently, functions and methods *cannot modify* the data associated with global variables of [value types](https://www.tradingview.com/pine-script-docs/language/type-system/#value-types).

Below, we edited the previous script to demonstrate this limitation. The following script version defines an `updateCounter()` function that attempts to modify the global `counter` variable from inside its scope using the same [+=](https://www.tradingview.com/pine-script-reference/v6/#op_+=) and [:=](https://www.tradingview.com/pine-script-reference/v6/#op_:=) operations as the example above. However, because the variable exists *outside* the function’s definition, the function *cannot* change its value. As such, a *compilation error* occurs:

To modify global data from within the scope of a function call, programmers can use global variables of [reference types](https://www.tradingview.com/pine-script-docs/language/type-system/#reference-types) instead of value types in the function’s definition. As explained in the [previous section](https://www.tradingview.com/pine-script-docs/language/type-system/#modifying-variables-vs-objects), scripts do *not* modify objects of these types by reassigning the variables that reference them. Instead, they *reassign fields* or use *setter functions*, depending on the type, to update the data that an object stores *elsewhere* in memory. Therefore, because a variable’s assigned reference *does not change* after a script modifies an object, functions *can* change the data associated with global variables of reference types, unlike those of value types.

For example, the script version below declares a [user-defined type](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) named `Counter` with an “int” field named `value`. Then, it creates a new object of that type with a call to `Counter.new()`, and assigns the returned reference to a persistent global variable named `myCounter`. The `updateCounter()` function in this script uses the [+=](https://www.tradingview.com/pine-script-reference/v6/#op_+=) and [:=](https://www.tradingview.com/pine-script-reference/v6/#op_:=) operators on the `value` *field* of the `Counter` object referenced by the `myCounter` variable rather than directly reassigning the variable. Although the `value` field’s assigned value can change during the execution of an `updateCounter()` call, the global variable itself remains unchanged; it still holds the reference to the *same* `Counter` object while the call executes. As a result, the script compiles successfully:

### [Copies vs. shared references](https://www.tradingview.com/#copies-vs-shared-references)

Variables of value types hold values that act as *independent copies*, because the only way to modify their data is through reassignment. If a script directly assigns one variable’s value to another variable, it can change either variable’s data later without affecting the other variable’s data in any way.

For example, the following script initializes a `myVar1` variable with a value of 10, and then initializes a `myVar2` variable using `myVar1`. Afterward, the script adds 10 to `myVar1` with the [+=](https://www.tradingview.com/pine-script-reference/v6/#op_+=) operator, and plots the values of both variables on the chart. The script plots two different values (20 and 10), because changes to the value of `myVar1` do not affect the data accessed by `myVar2`:

The same behavior does not apply to variables of reference types. Assigning the reference stored by one variable to another **does not** create a new *copy* of an object. Instead, both variables refer to the **same** object in memory. As a result, the script can access or change that object’s data through *either* variable and produce the same results.

The following example demonstrates this behavior. On the last historical bar, the script creates a new label with [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) and assigns the returned reference to the `myLabel1` variable. Then, it initializes the `myLabel2` variable using `myLabel1`. The script calls [label.set\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_color) to modify the label referenced by `myLabel1`, and then calls [label.set\_style()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_style) and [label.set\_text()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_text) to modify the one referenced by `myLabel2`.

A newcomer to reference types might expect this script to display *two* separate labels, with different colors, orientation, and text. However, the script shows only **one** label on the chart, and that label includes the changes from all `label.set_*()` calls. Modifying the label referenced by `myLabel2` directly affects the one referenced by `myLabel1`, and vice versa, because both variables refer to the **same** [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) object:

Most reference types, including [user-defined types](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types), feature a built-in `*.copy()` function. This function creates a new, *independent* object that contains the same data as the original object, and that new object has a *unique reference*. The script can modify the copied object’s data without directly affecting the original.

In the following example, we changed the previous script to initialize `myLabel2` using the expression `label.copy(myLabel1)`, which creates an independent copy of the label referenced by `myLabel1` and returns a new reference. Now, `myLabel1` and `myLabel2` refer to two *separate* labels, and changes to the label referenced by one of the variables do not affect the other:

### [Using ​`const`​ with reference types](https://www.tradingview.com/#using-const-with-reference-types)

Scripts can use the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword when declaring variables of most [reference types](https://www.tradingview.com/pine-script-docs/language/type-system/#reference-types), except for [plot](https://www.tradingview.com/pine-script-docs/language/type-system/#plot-and-hline), [hline](https://www.tradingview.com/pine-script-docs/language/type-system/#plot-and-hline), and [user-defined types](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types). However, with reference types, the keyword behaves *differently* than it does with [value types](https://www.tradingview.com/pine-script-docs/language/type-system/#value-types).

Recall that for a variable of a value type, the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword directly *restricts* the [qualifier](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers) of that variable to “const”, *and* it prevents the script from using the reassignment or compound assignment [operators](https://www.tradingview.com/pine-script-docs/language/operators/) to modify that variable — even if the assigned value from those operations is otherwise a constant.

For variables of reference types, using the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword to declare them also prevents a script from reassigning those variables. However, in contrast to its behavior with value types, the keyword **does not** set the *qualifier* of a reference-type variable to “const”. As explained in previous sections, reference types automatically inherit the “series” qualifier, because each call to a function that creates objects produces a *new* object with a *unique* reference — any call to the function in the code never returns the same object reference more than once.

For example, the script below creates an [array](https://www.tradingview.com/pine-script-docs/language/arrays/) of pseudorandom “float” values using [array.from()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from), and then assigns the returned reference to a variable declared using the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword on each bar. During each execution, the [array.from()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from) call creates a *new array* and returns a unique “series” reference. However, this script does *not* cause an error, even though the variable’s *qualifier* is “series”, because the variable’s assigned reference remains *consistent* for the rest of each execution:

However, if we use the [:=](https://www.tradingview.com/pine-script-reference/v6/#op_:=) operator to reassign the `randArray` variable, a compilation error occurs, because the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword prevents the script from assigning *another* array reference to the variable during each execution. For example:

It’s important to note that the [const](https://www.tradingview.com/pine-script-reference/v6/#type_const) keyword *does not* directly prevent a script from modifying a [collection](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) or [drawing object](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types) referenced by a variable or function parameter. Scripts can still use the available *setter functions* to change that object’s data, because those functions *do not* affect the identifier’s associated reference.

Below, we edited our script by including a call to [array.set()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.set). The call sets the first element of the array referenced by `randArray` to 0. Although the contents of the array change *after* each `randArray` declaration, the variable’s assigned reference does not, so no error occurs:
