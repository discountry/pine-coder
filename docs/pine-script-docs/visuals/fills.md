---
source: https://www.tradingview.com/pine-script-docs/visuals/fills
title: Fills
exported_at: 2026-02-06T10:53:19.789Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Visuals](https://www.tradingview.com/pine-script-docs/visuals/overview) / Fills

# [Fills](https://www.tradingview.com/#fills)

## [Introduction](https://www.tradingview.com/#introduction)

Some of Pine Script’s visual outputs, including [plots](https://www.tradingview.com/pine-script-docs/language/type-system/#plot-and-hline), [hlines](https://www.tradingview.com/pine-script-docs/language/type-system/#plot-and-hline), [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes), and [polylines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#polylines), allow one to fill the chart space they occupy with colors. Three different mechanisms facilitate filling the space between such outputs:

-   The [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function fills the space between two plots from [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) calls or two horizontal lines (hlines) from [hline()](https://www.tradingview.com/pine-script-reference/v6/#fun_hline) calls with a specified color.
-   Objects of the [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) type fill the space between [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) instances created with [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new).
-   Other drawing types, namely [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes) and [polylines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#polylines), have built-in properties that allow the drawings to fill the visual spaces they occupy.

## [​`plot()`​ and ​`hline()`​ fills](https://www.tradingview.com/#plot-and-hline-fills)

The [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function fills the space between two plots or horizontal lines. It has the following two signatures:

The `plot1`, `plot2`, `hline1`, and `hline2` parameters accept [plot](https://www.tradingview.com/pine-script-docs/language/type-system/#plot-and-hline) or [hline](https://www.tradingview.com/pine-script-docs/language/type-system/#plot-and-hline) IDs returned by [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) and [hline()](https://www.tradingview.com/pine-script-reference/v6/#fun_hline) function calls. The [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function is the only built-in that can use these IDs.

This simple example demonstrates how the [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function works with [plot and hline](https://www.tradingview.com/pine-script-docs/language/type-system/#plot-and-hline) IDs. It calls [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) and [hline()](https://www.tradingview.com/pine-script-reference/v6/#fun_hline) three times to display arbitrary values on the chart. Each of these calls returns an ID, which the script assigns to variables for use in the [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function. The values of `p1`, `p2`, and `p3` are “plot” IDs, whereas `h1`, `h2`, and `h3` reference “hline” IDs:

![image](https://www.tradingview.com/pine-script-docs/_astro/Fills-Fill-1.D9hBk6j5_24U1rL.webp)

It’s important to note that the [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function requires *either* two “plot” IDs or two “hline” IDs. One *cannot* mix and match these types in the function call. Consequently, programmers will sometimes need to use [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) where they otherwise might have used [hline()](https://www.tradingview.com/pine-script-reference/v6/#fun_hline) if they want to fill the space between a consistent level and a fluctuating series.

For example, this script calculates an `oscillator` based on the percentage distance between the chart’s [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) price and the 10-bar moving average from a [ta.sma()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.sma) call, then plots it on the chart pane. In this case, we wanted to fill the area between the `oscillator` and zero. Although we can display the zero level with [hline()](https://www.tradingview.com/pine-script-reference/v6/#fun_hline) since its value does not change, we cannot pass a “plot” and “hline” ID to the [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function. Therefore, we must use a [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) call for the level to allow the script to fill the space:

![image](https://www.tradingview.com/pine-script-docs/_astro/Fills-Fill-2.DlLq_93-_g6Y93.webp)

The `color` parameter of the [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function accepts a “series color” argument, meaning the fill’s color can change across chart bars. For example, this code fills the space between two moving average plots with 90% transparent green or red colors based on whether `ma1` is above `ma2`:

![image](https://www.tradingview.com/pine-script-docs/_astro/Fills-Fill-3.CN7oIx5s_1vmNq4.webp)

## [Line fills](https://www.tradingview.com/#line-fills)

While the [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function allows a script to fill the space between two [plots or hlines](https://www.tradingview.com/pine-script-docs/language/type-system/#plot-and-hline), it does not work with [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) objects. When a script needs to fill the space between [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), it requires a [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) object created by the [linefill.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_linefill.new) function. The function has the following signature:

The `line1` and `line2` parameters accept [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) IDs. These IDs determine the chart region that the [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) object will fill with its specified `color`. A script can update the `color` property of a [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) ID returned by this function by calling [linefill.set\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_linefill.set_color) with the ID as its `id` argument.

The behavior of linefills depends on the lines they reference. Scripts cannot move linefills directly, as the lines that a linefill uses determine the space it will fill. To retrieve the IDs of the [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines) referenced by a [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) object, use the [linefill.get\_line1()](https://www.tradingview.com/pine-script-reference/v6/#fun_linefill.get_line1) and [linefill.get\_line2()](https://www.tradingview.com/pine-script-reference/v6/#fun_linefill.get_line2) functions.

Any pair of [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) instances can only have *one* [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) between them. Successive calls to [linefill.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_linefill.new) using the same `line1` and `line2` arguments will create a new [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) ID that *replaces* the previous one associated with them.

The example below demonstrates a simple use case for linefills. The script calculates a `pivotHigh` and `pivotLow` series using the built-in [ta.pivothigh()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.pivothigh) and [ta.pivotlow()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.pivotlow) functions with constant `leftbars` and `rightbars` arguments. On the last confirmed historical bar, the script draws two extended lines. The first line connects the two most recent non-na `pivotHigh` values, and the second connects the most recent non-na `pivotLow` values.

To emphasize the “channel” formed by these lines, the script fills the space between them using [linefill.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_linefill.new):

![image](https://www.tradingview.com/pine-script-docs/_astro/Fills-Linefill-01.CW8L9l90_ZKe1QM.webp)

## [Box and polyline fills](https://www.tradingview.com/#box-and-polyline-fills)

The [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) and [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) types allow scripts to draw geometric shapes and other formations on the chart. Scripts create [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes) and [polylines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#polylines) with the [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) and [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) functions, which include parameters that allow the drawings to fill their visual spaces.

To fill the space inside the borders of a [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) with a specified color, include a `bgcolor` argument in the [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) function. To fill a polyline’s visual space, pass a `fill_color` argument to the [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) function.

For example, this script draws an octagon with a [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) and an inscribed rectangle with a [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) on the last confirmed historical bar. It determines the size of the drawings using the value from the `radius` variable, which corresponds to approximately one-fourth of the number of bars visible on the chart. We included `fill_color = color.new(color.blue, 60)` in the [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) call to fill the octagon with a translucent blue color, and we used `bgcolor = color.purple` in the [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) call to fill the inscribed rectangle with opaque purple:

![image](https://www.tradingview.com/pine-script-docs/_astro/Fills-Box-and-polyline-fills-1.FVYvEaBt_1tmoyk.webp)

See this manual’s [Lines and boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/) page to learn more about working with these types.
