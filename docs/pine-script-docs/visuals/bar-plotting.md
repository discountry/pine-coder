---
source: https://www.tradingview.com/pine-script-docs/visuals/bar-plotting
title: Bar plotting
exported_at: 2026-02-06T10:53:19.120Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Visuals](https://www.tradingview.com/pine-script-docs/visuals/overview) / Bar plotting

# [Bar plotting](https://www.tradingview.com/#bar-plotting)

## [Introduction](https://www.tradingview.com/#introduction)

The [plotcandle()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotcandle) built-in function is used to plot candles. [plotbar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotbar) is used to plot conventional bars.

Both functions require four arguments that will be used for the OHLC prices ([open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close)) of the bars they will be plotting. If one of those is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), no bar is plotted.

## [Plotting candles with ​`plotcandle()`​](https://www.tradingview.com/#plotting-candles-with-plotcandle)

The signature of [plotcandle()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotcandle) is:

This plots simple candles, all in blue, using the habitual OHLC values, in a separate pane:

![image](https://www.tradingview.com/pine-script-docs/_astro/BarPlotting-Plotcandle-1.DRLnC2kq_Z1j0wjf.webp)

To color them green or red, we can use the following code:

![image](https://www.tradingview.com/pine-script-docs/_astro/BarPlotting-Plotcandle-2.CJRFcfps_Z1tzvoP.webp)

Note that the `color` parameter accepts “series color” arguments, so constant values such as `color.red`, `color.lime`, `"#FF9090"`, as well as expressions that calculate colors at runtime, as is done with the `paletteColor` variable here, will all work.

You can build bars or candles using values other than the actual OHLC values. For example you could calculate and plot smoothed candles using the following code, which also colors wicks depending on the position of [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) relative to the smoothed close (`c`) of our indicator:

![image](https://www.tradingview.com/pine-script-docs/_astro/BarPlotting-Plotcandle-3.C3UsErKE_Z1DDKH.webp)

You may find it useful to plot OHLC values taken from a higher timeframe. You can, for example, plot daily bars on an intraday chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/BarPlotting-Plotcandle-4.BBez67E-_6Ng96.webp)

Note that:

-   We set the `behind_chart` parameter of the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) declaration to `false`. This causes our script’s candles to appear on top of the chart’s candles. Selecting “Visual Order/Bring to Front” from the script’s “More” menu achieves the same result.
-   The script displays candles only when two conditions are met:
    -   The chart is using an intraday timeframe (see the check on `timeframe.isintraday` in the [plotcandle()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotcandle) call). We do this because it’s not useful to show a daily value on timeframes higher or equal to 1D.
    -   The [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request%7Bdot%7Dsecurity) function returns non [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values (see `gaps = barmerge.gaps_on` in the function call).
-   We use a tuple (`[open, high, low, close]`) with [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request%7Bdot%7Dsecurity) to fetch four values in one call.
-   We create a lighter transparency for the body of our candles in the `bodyColor` variable initialization, so they don’t obstruct the chart’s candles.

## [Plotting bars with ​`plotbar()`​](https://www.tradingview.com/#plotting-bars-with-plotbar)

The signature of [plotbar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotbar) is:

Note that [plotbar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotbar) has no parameter for `bordercolor` or `wickcolor`, as there are no borders or wicks on conventional bars.

This plots conventional bars using the same coloring logic as in the second example of the previous section:

![image](https://www.tradingview.com/pine-script-docs/_astro/BarPlotting-Plotbar-1.Dolh7dC6_1AVTd1.webp)
