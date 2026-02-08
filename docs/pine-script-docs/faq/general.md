---
source: https://www.tradingview.com/pine-script-docs/faq/general
title: FAQ
exported_at: 2026-02-06T10:53:31.693Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [FAQ](https://www.tradingview.com/pine-script-docs/faq) / General

# [FAQ](https://www.tradingview.com/#faq)

## [Get real OHLC price on a Heikin Ashi chart](https://www.tradingview.com/#get-real-ohlc-price-on-a-heikin-ashi-chart)

Suppose, we have a Heikin Ashi chart (or Renko, Kagi, PriceBreak etc) and we’ve added a Pine script on it:

You may see that variable `c` is a Heikin Ashi *close* price which is not the same as real OHLC price. Because `close` built-in variable is always a value that corresponds to a visible bar (or candle) on the chart.

So, how do we get the real OHLC prices in Pine Script® code, if current chart type is non-standard? We should use `request.security` function in combination with `ticker.new` function. Here is an example:

In a similar way we may get other OHLC prices: *open*, *high* and *low*.

## [Get non-standard OHLC values on a standard chart](https://www.tradingview.com/#get-non-standard-ohlc-values-on-a-standard-chart)

Backtesting on non-standard chart types (e.g. Heikin Ashi or Renko) is not recommended because the bars on these kinds of charts do not represent real price movement that you would encounter while trading. If you want your strategy to enter and exit on real prices but still use Heikin Ashi-based signals, you can use the same method to get Heikin Ashi values on a regular candlestick chart:

## [Plot arrows on the chart](https://www.tradingview.com/#plot-arrows-on-the-chart)

You may use plotshape with style `shape.arrowup` and `shape.arrowdown`:

![image](https://www.tradingview.com/pine-script-docs/_astro/Buy_sell_chart1.CyNH3Z6U_2g4dui.webp)

You may use the `plotchar` function with any unicode character:

![image](https://www.tradingview.com/pine-script-docs/_astro/Buy_sell_chart2.bwHf9rIu_dfdYz.webp)

## [Plot a dynamic horizontal line](https://www.tradingview.com/#plot-a-dynamic-horizontal-line)

There is the function `hline` in Pine Script, but it is limited to only plot a constant value. Here is a simple script with a workaround to plot a changing hline:

## [Plot a vertical line on condition](https://www.tradingview.com/#plot-a-vertical-line-on-condition)

## [Access the previous value](https://www.tradingview.com/#access-the-previous-value)

## [Get a 5-days high](https://www.tradingview.com/#get-a-5-days-high)

Lookback 5 days from the current bar, find the highest bar, plot a star character at that price level above the current bar

![image](https://www.tradingview.com/pine-script-docs/_astro/Wiki_howto_range_analysis.BO6M_QVQ_ZvUgTy.webp)

## [Count bars in a dataset](https://www.tradingview.com/#count-bars-in-a-dataset)

Get a count of all the bars in the loaded dataset. Might be useful for calculating flexible lookback periods based on number of bars.

## [Enumerate bars in a day](https://www.tradingview.com/#enumerate-bars-in-a-day)

## [Find the highest and lowest values for the entire dataset](https://www.tradingview.com/#find-the-highest-and-lowest-values-for-the-entire-dataset)

## [Query the last non-na value](https://www.tradingview.com/#query-the-last-non-na-value)

You can use the script below to avoid gaps in a series:
