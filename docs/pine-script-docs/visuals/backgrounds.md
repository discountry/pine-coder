---
source: https://www.tradingview.com/pine-script-docs/visuals/backgrounds
title: Backgrounds
exported_at: 2026-02-06T10:53:17.085Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Visuals](https://www.tradingview.com/pine-script-docs/visuals/overview) / Backgrounds

# [Backgrounds](https://www.tradingview.com/#backgrounds)

The [bgcolor()](https://www.tradingview.com/pine-script-reference/v6/#fun_bgcolor) function changes the color of the script’s background. If the script is running in `overlay = true` mode, then it will color the chart’s background.

The function’s signature is:

Its `color` parameter allows a “series color” to be used for its argument, so it can be dynamically calculated in an expression.

If the correct transparency is not part of the color to be used, it can be be generated using the [color.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_color%7Bdot%7Dnew) function.

Here is a script that colors the background of trading sessions (try it on 30min EURUSD, for example):

![image](https://www.tradingview.com/pine-script-docs/_astro/Backgrounds-Sessions.CXTYPY8S_22dX0.webp)

Note that:

-   The script only works on chart timeframes of 30min or less. It prints an error message when the chart’s timeframe is higher than 30min.
-   When the [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) structure’s `else` branch is used because the chart’s timeframe is incorrect, the local block returns the `NO_COLOR` color so that no background is displayed in that case.
-   We first initialize constants using our base colors, which include the `40` transparency in hex notation at the end. 40 in the hexadecimal notation on the reversed 00-FF scale for transparency corresponds to 75 in Pine Script®‘s 0-100 decimal scale for transparency.
-   We provide color inputs allowing script users to change the default colors we propose.

In our next example, we generate a gradient for the background of a CCI line:

![image](https://www.tradingview.com/pine-script-docs/_astro/Backgrounds-CCI.D0GF9YXt_ZtOoQo.webp)

Note that:

-   We use the [ta.cci()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta%7Bdot%7Dcci) built-in function to calculate the indicator value.
-   We use the [ta.percentrank()](https://www.tradingview.com/pine-script-reference/v6/#ta.percentrank) built-in function to calculate `myCCIPosition`, i.e., the percentage of past `myCCI` values in the last 100 bars that are below the current value of `myCCI`.
-   To calculate the gradient, we use two different calls of the [color.from\_gradient()](https://www.tradingview.com/pine-script-reference/v6/#fun_color%7Bdot%7Dfrom_gradient) built-in: one for the bull gradient when `myCCIPosition` is in the 50-100% range, which means that more past values are below its current value, and another for the bear gradient when `myCCIPosition` is in the 0-49.99% range, which means that more past values are above it.
-   We provide inputs so the user can change the bull/bear colors, and we place both color input widgets on the same line using `inline = "1"` in both [input.color()](https://www.tradingview.com/pine-script-reference/v6/#fun_input%7Bdot%7Dcolor) calls.
-   We plot the CCI signal using two [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) calls to achieve the best contrast over the busy background: the first plot is a 3-pixel wide white background, the second [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) call plots the thin, 1-pixel wide black line.

See the [Colors](https://www.tradingview.com/pine-script-docs/visuals/colors/) page for more examples of backgrounds.
