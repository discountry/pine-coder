---
source: https://www.tradingview.com/pine-script-docs/faq/variables-and-operators
title: Variables and operators
exported_at: 2026-02-06T10:53:38.202Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [FAQ](https://www.tradingview.com/pine-script-docs/faq) / Variables and operators

# [Variables and operators](https://www.tradingview.com/#variables-and-operators)

## [What is the variable name for the current price?](https://www.tradingview.com/#what-is-the-variable-name-for-the-current-price)

In Pine Script®, the [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) variable represents the current price. It provides the *closing price* of each historical bar, and, for indicator scripts, the *current price* of the most recent realtime bar. The [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) value of an open bar can change on each tick to reflect the latest price.

Strategy scripts usually execute only once on each historical *and* realtime bar, at the bar close. Consequently, during a realtime bar, the [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) variable holds the *previous* bar’s closing price. However, if a script sets the `calc_on_every_tick` parameter of the [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration statement to `true`, the strategy executes with each price change of the realtime bar, like indicators do. As a result, [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) holds the latest realtime price update.

To reference the closing price of the previous bar, use `close[1]`. Learn more about using square brackets to reference previous values in the [history-referencing operator](https://www.tradingview.com/pine-script-docs/language/operators/#-history-referencing-operator) section.

## [Why declare variables with the ​`var`​ keyword?](https://www.tradingview.com/#why-declare-variables-with-the-var-keyword)

The [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword is useful for storing data across multiple bars. By default, the value assigned to a variable is *reset* and calculated again on each new bar. This process is called [rollback](https://www.tradingview.com/pine-script-docs/language/execution-model/#executions-on-realtime-bars).

If a script declares a variable with the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword, this *persistent* variable is initialized only *once*. Variables declared in the [global scope](https://www.tradingview.com/pine-script-docs/faq/programming/#what-does-scope-mean) are initialized on the first bar. Variables declared in a local block are initialized the first time that the local block executes. After its initial assignment, a persistent variable maintains its last value on subsequent bars until it is reassigned a new value.

In the example below, we demonstrate how to accumulate volume across bars, comparing an ordinary and a persistent “float” variable.

## [What is ​`varip`​ used for?](https://www.tradingview.com/#what-is-varip-used-for)

The [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) keyword declares variables whose values persist *within the same realtime bar*. This contrasts with the typical mode of Pine’s [execution model](https://www.tradingview.com/pine-script-docs/language/execution-model/), where variables are reset to their last committed value with *each realtime script execution*, potentially many times in each bar.

Recall that the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword allows a variable to retain its value from bar to bar — however, the value still resets on each script execution *within* a bar. The [varip](https://www.tradingview.com/pine-script-docs/language/variable-declarations/#varip) keyword takes this persistence a step further and escapes the [rollback process](https://www.tradingview.com/pine-script-docs/language/execution-model/#executions-on-realtime-bars), or re-initialization, on *each price update* within the same realtime bar.

As a result, [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) (which stands for “variable intrabar persist”) variables can perform calculations that span *across executions* in the same bar. For example, they can track the number of realtime updates that occur within a realtime bar.

It’s important to note that [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) only affects the behavior of code on realtime bars, not historical ones. Therefore, backtest results on strategies based on [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) variables might not accurately reflect the behavior of those historical bars. Similarly, calculations on historical bars won’t reproduce the script’s realtime behavior.

To distinguish between [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) and [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip), add the following script to a live market symbol. With realtime updates, the varip plot increments within a bar on each price update, whereas the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) plot stays constant within a bar:

![image](https://www.tradingview.com/pine-script-docs/_astro/Variables-and-operators-What-is-a-varip-1.BwPcn6VA_1BWdE3.webp)

Note that:

-   Both plots in the above script are the *same* for historical bars, because there are no intrabar updates on historical bars.

## [What’s the difference between ​`==`​, ​`=`​, and ​`:=`​?](https://www.tradingview.com/#whats-the-difference-between---and-)

The [\= operator](https://www.tradingview.com/pine-script-docs/language/operators/#-assignment-operator) declares and initializes variables, assigning a specific value to a named variable. For example, `a = 0` sets the variable `a` to hold the value 0.

The [:=](https://www.tradingview.com/pine-script-reference/v6/#op_:=) property reassigns values to existing variables. For instance, if a script declared `int a = 1`, a subsequent line `a := 2` updates the value of `a` to `2`, which is possible because integer variables are *mutable*, or changeable.

Finally, the [\==](https://www.tradingview.com/pine-script-reference/v6/#op_==) operator is a [comparison operator](https://www.tradingview.com/pine-script-docs/language/operators/#comparison-operators). It checks the equality between two values, returning a [Boolean](https://www.tradingview.com/pine-script-docs/language/type-system/#bool) (true/false) result. For instance, `a == b` is true if `a` and `b` hold the same value. The opposite operator is [!=](https://www.tradingview.com/pine-script-reference/v6/#op_!=), which is true if the two variables are *not* equal.

The following script initializes two variables `a` and `b`, reassigs `a`, and then performs and plots equality comparisons.

## [Can I use the ​`:=`​ operator to assign values to past values of a series?](https://www.tradingview.com/#can-i-use-the--operator-to-assign-values-to-past-values-of-a-series)

Historical values are fixed and cannot be changed. Just as we can’t alter the past in real life, scripts are unable to modify historical values in a series, because they are read-only. For example, the following script generates an error:

However, scripts *can* assign or reassign a value to the current instance of a series, and assign a historical value of a series to a variable. The following version of our script works without error.

## [Why do the OHLC built-ins sometimes return different values than the ones shown on the chart?](https://www.tradingview.com/#why-do-the-ohlc-built-ins-sometimes-return-different-values-than-the-ones-shown-on-the-chart)

The OHLC (Open, High, Low, Close) values displayed on the chart and the values returned by the [built-in](https://www.tradingview.com/pine-script-docs/language/built-ins/#built-in-functions) OHLC variables [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) can differ. This is because data feeds can contain price points that exceed a symbol’s defined *tick precision*. While visually, chart prices are always rounded to tick precision, the built-in variables maintain their original, unrounded values.

For instance, if an exchange feed provides a closing price of 30181.07, which is more precise than the symbol’s 0.1 tick size, the chart displays a rounded value of 30181.1, whereas the built-in variable holds the unrounded value of 30181.07.

Subtle differences, while not immediately obvious, can lead to significant outcomes, especially in scripts requiring precise calculations or when diagnosing unexpected behaviors in scripts. An example of this is in detecting crossover events. Discrepancies between unrounded and rounded values can cause scripts to identify crossover events in one scenario but not in the other.

One way to mitigate this issue is to round the OHLC built-in variables to the nearest tick size before using them in calculations. The script below highlights discrepancies between actual OHLC values and their rounded counterparts, visually indicating any differences by coloring the background red:

![image](https://www.tradingview.com/pine-script-docs/_astro/Variables-and-operators-Why-do-the-ohlc-built-ins-sometimes-return-different-values-than-the-ones-shown-on-the-chart-1.Bsg-hKpL_ZaqHIk.webp)

## [Why do some logical expressions not evaluate as expected when ​`na`​ values are involved?](https://www.tradingview.com/#why-do-some-logical-expressions-not-evaluate-as-expected-when-na-values-are-involved)

In Pine Script, every type of variable can take an [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) value — *except* Boolean variables, which can only be true or false. Here, [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) stands for “not available”, and signifies the absence of a value, similar to NULL in other programming languages.

Although Boolean values themselves cannot be [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), logical expressions that evaluate to true or false can depend on variables of other types that *can* be [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

This behavior can cause unexpected outcomes because any valid logical comparison that includes [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values *always returns false*.

The following example script evaluates a single comparison where one value is always [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). The user can choose which comparison to evaluate from a set. A label displays the chosen comparison and its result.

To avoid unwanted false negatives, write code that checks for [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values and, if necessary, replaces them. For a discussion of [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values and how to manage them, see the [​na​ value](https://www.tradingview.com/pine-script-docs/language/type-system/#na-value) section of the User Manual.
