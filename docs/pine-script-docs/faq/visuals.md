---
source: https://www.tradingview.com/pine-script-docs/faq/visuals
title: Visuals
exported_at: 2026-02-06T10:53:39.210Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [FAQ](https://www.tradingview.com/pine-script-docs/faq) / Visuals

# [Visuals](https://www.tradingview.com/#visuals)

## [Why can’t I use a plot in an ​`if`​ or ​`for`​ statement?](https://www.tradingview.com/#why-cant-i-use-a-plot-in-an-if-or-for-statement)

In Pine Script®, scripts cannot place [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) calls directly within [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) or [for](https://www.tradingview.com/pine-script-reference/v6/#kw_for) statements — or in any other [local scopes](https://www.tradingview.com/pine-script-docs/faq/programming/#what-does-scope-mean). The compiler needs to know about all plots during script compilation.

However, scripts *can* plot values conditionally, by changing the series or color of the plot.

Our example script plots two [ALMA](https://www.tradingview.com/support/solutions/43000594683/) moving averages only when the shorter average is below the longer one. It fills between the two averages on every bar, but the fill color is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) unless the shorter average is above or equal to the longer one.

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-Why-cant-i-use-a-plot-in-an-if-or-for-statement-1.3rjsIGWF_Z1AAQRi.webp)

Note that:

-   The script updates the Boolean variable that describes whether the moving averages are in bullish order — and thereby controls the plots and fill — in a *local scope*. However, the script declares it in the *global scope* so that the [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) and [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) calls can use it.
-   The moving averages are each plotted twice. The plots that display in the Data Window must be assigned to variables so that the [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function call can reference them. The [fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_fill) function cannot use the later plots, which display on the chart, because they have [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values when the fill color is not [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).
-   We use `plot.style_linebr` as the argument for the `style` parameter of the [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) function so that the plot does not span bars with an [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) plot value.

## [Can I plot diagonals between two points on the chart?](https://www.tradingview.com/#can-i-plot-diagonals-between-two-points-on-the-chart)

Scripts can plot diagonal lines between two points on a chart by using plots or line objects.

### [Using plots](https://www.tradingview.com/#using-plots)

The [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) function connects consecutive data points with straight lines.

The default value of the `style` argument for the [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) function is `plot.style_line`. This style of plot connects the plotted points on either side of bars that have [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) series values to each other with a line. If the points are at different heights, the lines are diagonal.

The functions [ta.pivotlow()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.pivotlow) and [ta.pivothigh()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.pivothigh) return [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) for all bars except those with identified pivots. The following example script draws diagonal lines joining pivot highs and lows using [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot).

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-Can-i-plot-diagonals-between-two-points-on-the-chart-1.Dcpal7Wj_1QXb2x.webp)

Note that:

-   The [ta.pivotlow()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.pivotlow) and [ta.pivothigh()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.pivothigh) functions confirm pivot highs and lows only after a specified number of bars, so the script must offset the plotted lines by the same number of bars. Plot offsets cannot change during script execution.

### [Using lines](https://www.tradingview.com/#using-lines)

[Line objects](https://www.tradingview.com/pine-script-docs/concepts/lines-and-boxes/#lines) provide more flexibility than plots. The [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) function can plot a line, symbol, or area only at the bar on which the script is executing (or at a *fixed* offset from it). In contrast, line objects can be created on *any* bar. Similarly, whereas plots are fixed once the bar closes, line properties can be updated at any time.

The following example script demonstrates these advantages. Like the example script in the previous section, [Using plots](https://www.tradingview.com/pine-script-docs/faq/visuals/#using-plots), this script draws lines between pivot highs and lows. In this case, however, the pivot highs and lows are confirmed an *unpredictable* number of bars afterwards, so plots are completely unsuitable for drawing lines between them. Line drawings are suitable because scripts can offset lines an arbitrary and dynamic number of bars into the past. The script below also retroactively *changes* the color of drawn lines, which are initially white, depending on whether the *next* line of the same type slopes up or down. Such updates are not possible with plots.

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-Can-i-plot-diagonals-between-two-points-on-the-chart-2.ZmicdTOe_Z1vv609.webp)

Note that:

-   This script creates custom pivots using a combination of a lookback similar to that used in [Williams Fractals](https://www.tradingview.com/support/solutions/43000591663-williams-fractal/) and price confirmation. Potential pivots require a candle in the counter-trend direction *followed by* a candle in the trend direction in order to confirm. This means that the candle on which pivots confirm cannot be predicted, unlike Williams pivots.
-   Because the pivot is an arbitrary number of bars back from the confirming candle, we cannot plot circles to highlight the pivots, as we did for the script example in the previous section.
-   We use an [enum](https://www.tradingview.com/pine-script-docs/language/enums/#enums) to store the state of the pivot confirmation process. This, together with a set of explicit rules for changing the state, forms a simple [state machine](https://en.wikipedia.org/wiki/Finite-state_machine). Such constructs can be easier to debug than maintaining and resetting multiple persistent global variables that depend on each other.
-   Scripts can create only a certain number of lines. The limit is set by the `max_lines_count` parameter of the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) or [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration. The default is 50, and the maximum is 500 per script.

## [How can I plot a line with gaps?](https://www.tradingview.com/#how-can-i-plot-a-line-with-gaps)

Scripts can plot lines with gaps on specific bars by setting the argument of *either* the `series` parameter or `color` parameter of the [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) function to [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) for some bars.

Note that this is different to plotting dashed lines using `linestyle = plot.linestyle_dashed` in the [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) call, which plots a line with gaps at regular intervals that do not correspond to particular bars.

Using [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values for the color or series enables scripts to omit a plot on an *arbitrary* selection of bars. These two methods have different effects:

-   An [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) *color* value omits the plotted line from the most recent bar with a non-na value to the first bar with an [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) value. The size of the gap is equal to the number of consecutive bars with [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values.
-   An [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) *series* value omits the plot point for each bar with an [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) value, effectively **increasing the size of the gap by one bar**.

The following example script shows the effect of these two methods. It plots two straight lines above the chart bars, one using each method. At a configurable interval, the `series` or `color` argument is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), and the background color changes for that bar.

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-How-can-i-plot-a-line-with-gaps-1.D6RMbvkI_25YWKB.webp)

Note that:

-   The style for the plot with [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) `series` values must be `plot.style_linebr` in order to show gaps. The default value of `plot.style_line` fills in the gaps.

## [How do I plot a line using start/stop criteria?](https://www.tradingview.com/#how-do-i-plot-a-line-using-startstop-criteria)

To plot a line based on start and stop criteria, consider the following structured approach:

1.  Define start and stop conditions.
2.  Control variables for *when* and *where* to plot.
3.  Choose a plotting style. Use [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) for either the `series` or `color` parameter of the [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) function. See the section [How can I plot a line with gaps?](https://www.tradingview.com/pine-script-docs/faq/visuals/#how-can-i-plot-a-line-with-gaps) above for examples.
4.  Optionally, use debug. For example, plot logical states using the [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) function.

In the following example script, the start condition is the detection of a new pivot. The start condition turns on the `doPlot` Boolean flag that controls when to plot, and captures the value to plot in the `savedValue` “float” variable. The stop condition is price closing above the pivot level. The script uses a bar timer as an extra stop condition. Either stop condition turns off the flag and *resets* the plot value to [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). The script plots debug characters for all logical conditions.

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-How-do-i-plot-a-line-using-start-stop-criteria-1.D0se5nwy_Z2vPKB6.webp)

Note that:

-   The order in which scripts turn conditions on and off is important when dealing with persistent states, both in terms of the order in the script and within ternary conditions.

## [How can I plot a support or trend line?](https://www.tradingview.com/#how-can-i-plot-a-support-or-trend-line)

*Support* is a horizontal zone on a chart where analysts consider that a declining price is likely to turn upwards. Conversely, *resistance* is a horizontal area from which a rising price is likely to turn downwards. Trend lines are usually diagonal lines that function as support or resistance.

Different analysts — and different Pine scripts — understand and implement support, resistance, and trend lines differently. In the sections below, we provide some simple examples.

### [Plotting support and resistance](https://www.tradingview.com/#plotting-support-and-resistance)

The following example script tracks levels of support and resistance until price action breaks them. The script uses the `ta.pivot*()` built-in functions to detect pivot highs and lows, then draws horizontal lines from these points. This script visualizes lows as support (green lines) and highs as resistance (red lines) for simplicity. If the [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) of a bar crosses a line, the script stops extending that line:

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-How-do-i-plot-a-support-or-a-trend-line-1.zCbz0Lc8_ZAn82Y.webp)

Note that:

-   When price crosses a line, it becomes inactive. The script no longer updates inactive lines and does not extend them to the right.
-   We store lines in one of two arrays, and remove lines from their array if they become inactive. Removing an object from an array does *not* delete the object.

### [Plotting trend lines](https://www.tradingview.com/#plotting-trend-lines)

The following example script uses the `ta.pivot*()` built-in functions to detect pivot highs and lows, and then draws lines that connect the two most recent pivots of the same type. The lines extend indefinitely to the right. If the script draws a new line that causes the total number of lines to exceed a specified maximum number, it deletes the oldest line:

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-How-do-i-plot-a-support-or-a-trend-line-2.CDeAY9mr_ZHDbMR.webp)

Note that:

-   For simplicity, we do not deactivate lines when price crosses them. For an example of how to do this, see the example script from the previous section, [Plotting support and resistance](https://www.tradingview.com/pine-script-docs/faq/visuals/#plotting-support-and-resistance).
-   We store the lines in arrays, which makes it easier to manage them. In this script, unlike in the example script in the previous section, we delete the line object at the same time as we remove it from the array.

## [How can I use colors in my indicator plots?](https://www.tradingview.com/#how-can-i-use-colors-in-my-indicator-plots)

The strategic use of color in indicator plots helps comprehension, pattern and trend recognition, and differentiation of categories or values. For example, different hues can represent different data thresholds, and gradients can indicate increases or decreases in values. When a script transforms numbers into colors in an intelligent way, it enhances the user’s ability to spot anomalies, trends, and significant data points. Here are some Pine features that script authors can use to work with colors:

**Predefined colors**

Without needing to specify hexadecimal or RGB (Red Green Blue) values, programmers can use predefined [color constants](https://www.tradingview.com/pine-script-docs/concepts/colors/#constant-colors), such as [color.red](https://www.tradingview.com/pine-script-reference/v6/#var_color.red). In the Pine Editor, clicking the automatically generated color swatch next to a color constant opens up a color picker; choosing a different color from the picker updates the code that defines the color.

**Custom colors**

For a more personalized appearance, programmers can create custom colors, either by specifying a hexadecimal code, or by using the [color.rgb()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.rgb) function to specify the RGB values. For the hexadecimal and RGB equivalents of the built-in color constants, see the table in the [Constant colors](https://www.tradingview.com/pine-script-docs/concepts/colors/#constant-colors) section.

**Transparency settings**

The [color.new()](https://www.tradingview.com/pine-script-docs/concepts/colors/#colornew) function can create colors with a specific transparency. The `transp` parameter can even take series values, meaning that a single color declaration can provide a color with dynamic transparency.

**Conditional coloring**

Scripts can assign different colors to variables based on logical conditions. Programmers can use [conditional colors](https://www.tradingview.com/pine-script-docs/concepts/colors/#conditional-coloring) to color plots, fills, shapes, drawings, or the chart background differently on different bars.

**Gradient transitions**

The [color.from\_gradient()](https://www.tradingview.com/pine-script-reference/v6/#fun_color%7Bdot%7Dfrom_gradient) function creates color gradients that can highlight shifts in data values while ensuring a smooth transition between colors. For detailed guidance and innovative examples on implementing gradients, consult the [Color Gradient Framework](https://www.tradingview.com/script/hqH4YIFa-Color-Gradient-Framework-PineCoders/) by PineCoders.

**Fills**

Scripts can [create shaded areas](https://www.tradingview.com/pine-script-docs/concepts/fills/) between lines, plots, or hlines, as well as within boxes and polylines. Fills can be especially useful for highlighting ranges, zones, or contrasts.

In our example script below, we use various color display techniques such as conditional colors, fills, and gradients to depict areas of rising or falling values, as well as overbought and oversold levels. The script automatically recognizes whether the user’s chart background is light or dark, and adjusts the color scheme accordingly. For a light theme, it captures the ambiance of a day at the beach with coastal teal and coral hues, while for a dark theme, it reflects the vibrant neon hues of city nightlife:

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-How-can-i-use-colors-in-my-indicator-plots-1.Cp4v-X8j_1uxHru.webp)

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-How-can-i-use-colors-in-my-indicator-plots-2.BUNwe5Dz_Z17G4Vs.webp)

Note that:

-   TSI and signal plots use distinct colors for each plot, with different colors for rising and falling values.
-   We implement horizontal lines to demarcate overbought and oversold zones and fill between them with a color gradient. This gives the areas an appearance of scaled severity as the plots travel through them.
-   We fill between the signal line and the overbought and oversold levels with another gradient if the plot exceeds either, to further emphasize potential irregularities.
-   The script uses the [plotcandle()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotcandle) function to create bordered column bars painted in bullish or bearish hues based on the trend’s direction, serving as a visually distinct histogram that depicts the distance between the TSI and signal line.
-   We use a four-color fill between the TSI and signal line to clarify trend direction and changes in trend. For instance, an upward trend with a declining TSI features a distinct color from the general rising trend hue.

## [How do I make my indicator plot in the main chart pane?](https://www.tradingview.com/#how-do-i-make-my-indicator-plot-in-the-main-chart-pane)

By default, new scripts display in a separate pane. To make a script display in the main chart pane instead, use `overlay = true` in the [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) or [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) declaration statement:

The default value of the `overlay` parameter is `false`. If a programmer changes the value of the `overlay` parameter *after* an indicator was already added to the chart, they need to remove the indicator and add it to the chart again for the change to take effect.

Note that users of an indicator can move scripts from a separate pane to the chart pane and vice-versa using the “Move to” option from the “More” script menu, regardless of the value of the `overlay` parameter.

## [How can I plot vertical lines on a chart?](https://www.tradingview.com/#how-can-i-plot-vertical-lines-on-a-chart)

Scripts can plot vertical lines in three main ways:

-   Drawing lines
-   Plotting histograms
-   Coloring the background

### [By drawing lines](https://www.tradingview.com/#by-drawing-lines)

Advatages of drawing vertical lines include that lines can be drawn on past or future bars. Each script can draw up to a maximum of 500 lines. If a script draws a line that has both its x coordinates at the same bar, different y coordinates, and extends in both directions, the line is vertical. The following example script draws vertical lines every 10 bars:

### [By plotting histograms](https://www.tradingview.com/#by-plotting-histograms)

Histogram plots that join a very large number and a very low number appear as vertical lines. Advantages of using histogram plots include that there is no limit on the number of lines. With this method, unlike using line drawings, the user must right-click the price scale and select “Scale price chart only” to avoid distorting the chart vertically. Scripts can plot histograms, like all types of plot, only on the bar where the script is executing or at a *fixed* offset.

The following example script plots a very large number, 10e20, every 10 bars, and sets the base of the histogram to its negative value:

### [By coloring the background](https://www.tradingview.com/#by-coloring-the-background)

Coloring the background for a single bar displays as a vertical line. Advantages of this method include simplicity, no limit on the number of lines, and no need to adjust the price scale. Disadvantages include no control of the width of the line — it is always exactly one bar wide, and the width scales with the number of bars that display on the chart. Scripts can change background color only on the bar on which the script is currently executing; offsetting the change is not possible.

## [How can I toggle hline() levels on and off?](https://www.tradingview.com/#how-can-i-toggle-hline-levels-on-and-off)

Scripts can toggle the display of horizontal levels plotted using [hline()](https://www.tradingview.com/pine-script-reference/v6/#fun_hline) in several ways. Conditionally setting the argument of the `price` or `color` parameter to [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) shows or hides the level in a similar way that setting the `series` or `color` to [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) does for plotted lines, as described in the entry [How do I plot a line using start/stop criteria?](https://www.tradingview.com/pine-script-docs/faq/visuals/#how-do-i-plot-a-line-using-startstop-criteria) above.

Additionally, the `display` parameter of the [hline()](https://www.tradingview.com/pine-script-reference/v6/#fun_hline) function can take an input value as its argument. This parameter controls where the line displays.

The following example script demonstrates all of these methods:

## [How can I draw lines or labels into the future?](https://www.tradingview.com/#how-can-i-draw-lines-or-labels-into-the-future)

Individual *plotted* lines and shapes cannot be drawn into the future — only the entire series can be offset. By contrast, scripts can extend any *drawn* lines or boxes, or position drawn labels, at an arbitrary distance beyond the last data point. There are two ways to achieve this: using [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index) and using [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_time).

### [Using bar\_index](https://www.tradingview.com/#using-bar_index)

The [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index) built-in variable represents the sequential number of the current bar, starting from zero for the first bar in the chart history and incrementing by 1 for each subsequent bar. Drawing objects with their `xloc` parameter set to [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index) can use a `bar_index` as their x coordinates. If the `xloc` parameter is not specified, it defaults to [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index).

To project a certain number of bars into the future or past, simply add or subtract that number from the current [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index). For instance, `bar_index + 20` positions the object 20 bars into the future.

The following example script draws lines and labels on the most recent pivot high and low, and extends the lines into the future beyond the last bar:

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-How-can-i-draw-lines-or-labels-into-the-future-1.jzxOMGSo_10l2GW.webp)

Note that:

-   We update the properties of the drawings each time we get a pivot. In this section, we call the setting functions for the lines and labels in the normal way.
-   On the last bar of the dataset, we adjust the `x2` point of both lines and the `x` point of the labels to extend into the future by the user-defined offset amount. In this section, for demonstration purposes, we call the same setting functions as [methods](https://www.tradingview.com/pine-script-docs/language/methods/#methods) by using dot notation syntax.

### [Using time](https://www.tradingview.com/#using-time)

Drawing objects can also be positioned based on UNIX time values, by using [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_time) for an object’s `xloc` parameter. The time values can be timestamps, or a bar’s open time, or any other calculated time.

By using time to position objects, there is no limitation as to how far into the future objects can display. Any valid timestamp positions the object accordingly.

There are some challenges to this method, however:

-   Project a specific number of bars into the future using time can be complex. Failing to account for weekends and market holidays can lead to discrepancies in non-24/7 markets. For instance, trying to project 10 hourly bars ahead on a Friday evening might inadvertently position the object during a non-trading weekend slot.
-   Bar [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) is based on UNIX time. When using raw date values, it’s important to consider both the exchange’s time zone and the user’s local settings. Discrepancies can arise due to time zone differences, leading to objects displaying in unexpected positions on the chart. This can be particularly confusing if users of the script are located in various time zones or if the script is used on symbols from exchanges in different regions.

For help in displaying objects a specific number of time units into the future, refer to the [Time Offset Calculation Framework](https://www.tradingview.com/script/5mZ7hV66-Time-Offset-Calculation-Framework-PineCoders-FAQ/) by Pinecoders.

## [How can I keep only the last *n* number of drawings?](https://www.tradingview.com/#how-can-i-keep-only-the-last-n-number-of-drawings)

The two most robust and scalable ways to keep only the last *n* number of drawing objects are:

-   Using the appropriate built-in `*.all` array.
-   Adding drawings to an array and using the array as a queue.

### [Using a ​`*.all`​ array](https://www.tradingview.com/#using-a-all-array)

The quickest and easiest method to limit the number of drawings displayed is to use the built-in `*.all` array for the drawing type. These arrays automatically contain all drawings of that type that currently display on the chart.

The `*.all` arrays are *read-only*. Scripts cannot change the arrays directly by pushing or shifting elements, but they can *update* or *delete* elements in the arrays. The following example script keeps a maximum of 10 labels on the chart. It gets the first label’s ID via the [array.first()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.first) function and then deletes that label with the [label.delete](https://www.tradingview.com/pine-script-reference/v6/#fun_label.delete) function.

Note that:

-   The items in the array are in the order that they were drawn, so if a script displays drawings in a different order than it creates them, using a `*.all` array gives unpredictable results.
-   Only built-in drawing types have `*.all` arrays available, so if a script uses [objects of user-defined types](https://www.tradingview.com/pine-script-docs/language/objects/) as containers for several drawings, using an array as a queue instead is the only option.
-   When the script deletes a label, the label is *also* automatically removed from the [label.all](https://www.tradingview.com/pine-script-reference/v6/#var_label.all) array. By contrast, if a script adds drawings to an array manually, it must both remove the object from the array *and* delete it. In this case, [array.shift()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.shift) is usually the best choice, because it removes the first value from an array and returns it for further manipulation.

### [Using an array as a queue](https://www.tradingview.com/#using-an-array-as-a-queue)

A more flexible method to keep only the last *n* number of drawings is to [use an array as a queue](https://www.tradingview.com/pine-script-docs/language/arrays/#using-an-array-as-a-queue). Each time the script adds a new element to the array, it removes the oldest element. This is possible because each element in an array has a unique *index*, and array indexes *always* begin at zero. If we remove element `0` from an array with several elements, the element that was at index `1` is now at index `0`, the element at index `2` moves down to index `1`, and so on.

The following example script uses this behavior to keep a queue of labels and a queue of vertical lines to a defined user-configurable length. We demonstrate two different methods of managing the size of arrays:

-   For labels, we create an array of the correct size, and always remove the same number of objects as we add. This method is simpler, but it requires programmers to ensure that objects are always added and removed in the same quantities (for example, by using a function to add and remove elements).
-   For lines, we create an *empty* array, append lines to it, and only delete the oldest element if the array exceeds the maximum size. This more robust method is especially suitable for larger arrays, because the size of the array becomes meaningful: it corresponds to the number of — for example — lines drawn on the chart.

## [Is it possible to draw geometric shapes?](https://www.tradingview.com/#is-it-possible-to-draw-geometric-shapes)

Geometric shapes can illustrate patterns, mark zones of interest, or create other visual aids for technical analysis. Scripts can use two main methods for drawing shapes: [polylines](https://www.tradingview.com/pine-script-docs/concepts/lines-and-boxes/#polylines) and [lines](https://www.tradingview.com/pine-script-docs/concepts/lines-and-boxes/#lines).

### [Drawing with polylines](https://www.tradingview.com/#drawing-with-polylines)

Polylines offer an efficient method for constructing complex shapes on a chart. To draw a shape with polylines, follow these steps:

1.  Create an array containing objects of type [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) that define the vertices of your desired shape.
2.  Pass this array to the [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) function. This function draws sequential lines between the points in the order they appear in the array.
3.  Choose between straight or curved lines, enabling the creation of a diverse range of shapes.

This method is particularly useful for joining many points with a single object. A single polyline object can join up to 10,000 points, and one script can contain up to 100 polyline objects.

The following example script creates five sets of *interactive points* by placing price and time inputs inline. When the user adds the script to the chart, the script prompts them to place five points on the chart. The script adds the points to an array and passes the array to the [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) function, which connects the points with lines, constructing a shape.

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-Is-it-possible-to-draw-geometric-shapes-1.ChBhMig6_Z1cPYDn.webp)

Note that:

-   The five sets of time and price inputs are *paired* to form interactive points because they share matching `inline` arguments.

### [Drawing with lines](https://www.tradingview.com/#drawing-with-lines)

Lines are simpler than polylines. A [line](https://www.tradingview.com/pine-script-docs/concepts/lines-and-boxes/#lines) in Pine Script is straight connection between two points. Here’s how to use lines for drawing shapes:

-   Determine the start and end points for each line, recognizing that every edge of your shape must be delineated separately.
-   For each side of the shape, input the precise starting and ending coordinates to create individual line segments.
-   Ensure that the end of one line meets the start of the next, to form a closed shape.

An advantage of using separate lines is that scripts can customize the style of each line separately. Additionally, arrays are optional for line management — as opposed to mandatory for polylines — which can result in simpler code in some cases. For large, complex shapes, however, polylines are more convenient.

The following example script creates six sets of *interactive points* by pairing price and time inputs, using the same `inline` arguments. When the script is added to the chart, it prompts the user to click six points on the chart (because the inputs use `confirm = true`). The script joins the points and creates two triangles.

![image](https://www.tradingview.com/pine-script-docs/_astro/Visuals-Is-it-possible-to-draw-geometric-shapes-2.DEB53-5u_Z1mummy.webp)

## [How can I color the chart’s background on a condition detected on the last bar?](https://www.tradingview.com/#how-can-i-color-the-charts-background-on-a-condition-detected-on-the-last-bar)

The usual way to color the chart background is by calling the [bgcolor()](https://www.tradingview.com/pine-script-reference/v6/#fun_bgcolor) function, which colors the chart background *for the bar on which it is called*. The background for a particular bar cannot be changed on later bars, and bars cannot be colored retroactively, using this method.

To color the entire chart background based on a condition detected on the last bar, one workaround is to use a table sized to the visible area of the chart, and color the background of the cell. See this example in the page on [tables](https://www.tradingview.com/pine-script-docs/concepts/tables/#coloring-the-charts-background).
