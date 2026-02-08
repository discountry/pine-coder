---
source: https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes
title: Lines and boxes
exported_at: 2026-02-06T10:53:20.521Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Visuals](https://www.tradingview.com/pine-script-docs/visuals/overview) / Lines and boxes

# [Lines and boxes](https://www.tradingview.com/#lines-and-boxes)

## [Introduction](https://www.tradingview.com/#introduction)

Pine Script® facilitates drawing lines, boxes, and other geometric formations from code using the [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), and [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) types. These types provide utility for programmatically drawing support and resistance levels, trend lines, price ranges, and other custom formations on a chart.

Unlike [plots](https://www.tradingview.com/pine-script-docs/visuals/plots/), the flexibility of these types makes them particularly well-suited for visualizing current calculated data at virtually any available point on the chart, irrespective of the chart bar the script executes on.

[Lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes), and [polylines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#polylines) are *objects*, like [labels](https://www.tradingview.com/pine-script-docs/visuals/text-and-shapes/#labels), [tables](https://www.tradingview.com/pine-script-docs/visuals/tables/), and other *special types*. Scripts reference objects of these types using IDs, which act like *pointers*. As with other objects, [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), and [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) IDs are qualified as “series” values, and all functions that manage these objects accept “series” arguments.

Lines drawn by a script may be vertical, horizontal, or angled. Boxes are always rectangular. Polylines sequentially connect multiple vertical, horizontal, angled, or curved line segments. Although all of these drawing types have different characteristics, they do have some things in common:

-   [Lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes), and [polylines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#polylines) can have coordinates at any available location on the chart, including ones at future times beyond the last chart bar.
-   Objects of these types can use [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) instances to set their coordinates.
-   The x-coordinates of each object can be bar index or time values, depending on their specified `xloc` property.
-   Each object can have one of multiple predefined line styles.
-   Scripts can call the functions that manage these objects from within the scopes of [loops](https://www.tradingview.com/pine-script-docs/language/loops/) and [conditional structures](https://www.tradingview.com/pine-script-docs/language/conditional-structures/), allowing iterative and conditional control of their drawings.
-   There are limits on the number of these objects that a script can reference and display on the chart. A single script instance can display up to 500 lines, 500 boxes, and 100 polylines. Users can specify the maximum number allowed for each type via the `max_lines_count`, `max_boxes_count`, and `max_polylines_count` parameters of the script’s [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) or [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration statement. If unspecified, the default is ~50. As with [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) and [table](https://www.tradingview.com/pine-script-reference/v6/#type_table) types, lines, boxes, and polylines utilize a *garbage collection* mechanism that deletes the oldest objects on the chart when the total number of drawings exceeds the script’s limit.

## [Lines](https://www.tradingview.com/#lines)

The built-ins in the `line.*` namespace control the creation and management of [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) objects:

-   The [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) function creates a new line.
-   The `line.set_*()` functions modify line properties.
-   The `line.get_*()` functions retrieve values from a line instance.
-   The [line.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.copy) function clones a line instance.
-   The [line.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.delete) function deletes an existing line instance.
-   The [line.all](https://www.tradingview.com/pine-script-reference/v6/#var_line.all) variable references a read-only [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) containing the IDs of all lines displayed by the script. The array’s size depends on the `max_lines_count` of the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) or [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration statement and the number of lines the script has drawn.

Scripts can call `line.set_*()`, `line.get_*()`, [line.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.copy), and [line.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.delete) built-ins as functions or [methods](https://www.tradingview.com/pine-script-docs/language/methods/).

### [Creating lines](https://www.tradingview.com/#creating-lines)

The [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) function creates a new [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) instance to display on the chart. It has the following signatures:

The first overload of this function contains the `first_point` and `second_point` parameters. The `first_point` is a [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) representing the start of the line, and the `second_point` is a [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) representing the line’s end. The function copies the information from these [chart points](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) to determine the line’s coordinates. Whether it uses the `index` or `time` fields from the `first_point` and `second_point` as x-coordinates depends on the function’s `xloc` value.

The second overload specifies `x1`, `y1`, `x2`, and `y2` values independently, where `x1` and `x2` are [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) values representing the starting and ending x-coordinates of the line, and `y1` and `y2` are [float](https://www.tradingview.com/pine-script-reference/v6/#type_float) values representing the y-coordinates. Whether the line considers the `x` values as bar indices or timestamps depends on the `xloc` value in the function call.

Both overloads share the same additional parameters:

`xloc`

Controls whether the x-coordinates of the new line use bar index or time values. Its default value is [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index).

When calling the first overload, using an `xloc` value of [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index) tells the function to use the `index` fields of the `first_point` and `second_point`, and a value of [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_time) tells the function to use the `time` fields of the points.

When calling the second overload, an `xloc` value of [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index) prompts the function to treat the `x1` and `x2` arguments as bar index values. When using [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_time), the function will treat `x1` and `x2` as time values.

When the specified x-coordinates represent *bar index* values, it’s important to note that the minimum x-coordinate allowed is `bar_index - 10000`. For larger offsets, one can use [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_time).

`extend`

Determines whether the drawn line will infinitely extend beyond its defined start and end coordinates. It accepts one of the following values: [extend.left](https://www.tradingview.com/pine-script-reference/v6/#var_extend.left), [extend.right](https://www.tradingview.com/pine-script-reference/v6/#var_extend.right), [extend.both](https://www.tradingview.com/pine-script-reference/v6/#var_extend.both), or [extend.none](https://www.tradingview.com/pine-script-reference/v6/#var_extend.none) (default).

`color`

Specifies the color of the line drawing. The default is [color.blue](https://www.tradingview.com/pine-script-reference/v6/#var_color.blue).

`style`

Specifies the line’s style, which can be any of the options listed in this page’s [Line styles](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#line-styles) section. The default value is [line.style\_solid](https://www.tradingview.com/pine-script-reference/v6/#var_line.style_solid).

`width`

Controls the width of the line, in pixels. The default value is 1.

`force_overlay`

If `true`, the drawing will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is `false`.

The example below demonstrates how one can draw lines in their simplest form. This script draws a new vertical line connecting the [open](https://www.tradingview.com/pine-script-reference/v6/#var_open) and [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) prices at the horizontal center of each chart bar:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Lines-Creating-lines-1.B2RdyvXG_1Vqnm2.webp)

Note that:

-   If the `firstPoint` and `secondPoint` reference identical coordinates, the script will *not* display a line since there is no distance between them to draw. However, the line ID will still exist.
-   The script will only display approximately the last 50 lines on the chart, as it does not have a specified `max_lines_count` in the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) function call. Line drawings persist on the chart until deleted using [line.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.delete) or removed by the garbage collector.
-   The script *redraws* the line on the open chart bar (i.e., the bar with an orange background highlight) until it closes. After the bar closes, it will no longer update the drawing.

Let’s look at a more involved example. This script uses the previous bar’s [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2) price and the current bar’s [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) and [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) prices to draw a fan with a user-specified number of lines projecting a range of hypothetical price values for the following chart bar. It calls [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) within a [for](https://www.tradingview.com/pine-script-docs/language/loops/#for-loops) loop to create `linesPerBar` lines on each bar:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Lines-Creating-lines-2.DqR4SD_f_2jEAVG.webp)

Note that:

-   We’ve included `max_lines_count = 500` in the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) function call, meaning the script preserves up to 500 lines on the chart.
-   Each [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) call *copies* the information from the [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) referenced by the `firstPoint` and `secondPoint` variables. As such, the script can change the `price` field of the `secondPoint` on each loop iteration without affecting the y-coordinates in other lines.

### [Modifying lines](https://www.tradingview.com/#modifying-lines)

The `line.*` namespace contains multiple *setter* functions that modify the properties of [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) instances:

-   [line.set\_first\_point()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_first_point) and [line.set\_second\_point()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_second_point) respectively update the start and end points of the `id` line using information from the specified `point`.
-   [line.set\_x1()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_x1) and [line.set\_x2()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_x2) set one of the x-coordinates of the `id` line to a new `x` value, which can represent a bar index or time value depending on the line’s `xloc` property.
-   [line.set\_y1()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_y1) and [line.set\_y2()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_y2) set one of the y-coordinates of the `id` line to a new `y` value.
-   [line.set\_xy1()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_xy1) and [line.set\_xy2()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_xy2) update one of the `id` line’s points with new `x` and `y` values.
-   [line.set\_xloc()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_xloc) sets the `xloc` of the `id` line and updates both of its x-coordinates with new `x1` and `x2` values.
-   [line.set\_extend()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_extend) sets the `extend` property of the `id` line.
-   [line.set\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_color) updates the `id` line’s `color` value.
-   [line.set\_style()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_style) changes the `style` of the `id` line.
-   [line.set\_width()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_width) sets the `width` of the `id` line.

All setter functions directly modify the `id` line passed into the call and do not return any value. Each setter function accepts “series” arguments, as a script can change a line’s properties throughout its execution.

The following example draws lines connecting the opening price of a `timeframe` to its closing price. The script uses the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword to declare `periodLine` and the variables that reference [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) objects (`openPoint` and `closePoint`) only on the *first* chart bar, and it assigns new references to these variables over its execution. After detecting a new bar on the specified timeframe with [timeframe.change](https://www.tradingview.com/pine-script-reference/v6/#fun_timeframe.change), the script uses [line.set\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_color) to set the `color` property of the current line referenced by `periodLine`, creates new chart points for `openPoint` and `closePoint` using [chart.point.now()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.now), calls [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) to create another line anchored to those points, then assigns the new line’s reference to `periodLine`.

On other bars where the `periodLine` reference is not [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), the script assigns a new [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) reference to the `closePoint` variable, then uses [line.set\_second\_point()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_second_point) and [line.set\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_color) as [methods](https://www.tradingview.com/pine-script-docs/language/methods/) to update the end coordinate and color of the latest line:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Lines-Modifying-lines-1.9MbH8maN_1T4Dvi.webp)

Note that:

-   Each line drawing in this example uses the [line.style\_arrow\_right](https://www.tradingview.com/pine-script-reference/v6/#var_line.style_arrow_right) style. See the [Line styles](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#line-styles) section below for an overview of all available style settings.

### [Line styles](https://www.tradingview.com/#line-styles)

Users can control the style of their scripts’ line drawings by passing one of the following variables as the `style` argument in their [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) or [line.set\_style()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_style) function calls:

Argument

Line

`line.style_solid`

![line_style_solid](https://www.tradingview.com/pine-script-docs/_astro/LinesAndBoxes-LineStyles-solid.DhD1RUy8_12kPg2.webp)

`line.style_dotted`

![line_style_dotted](https://www.tradingview.com/pine-script-docs/_astro/LinesAndBoxes-LineStyles-dotted.ChjUGoWk_Z25Ho6S.webp)

`line.style_dashed`

![line_style_dashed](https://www.tradingview.com/pine-script-docs/_astro/LinesAndBoxes-LineStyles-dashed.RIt4NsM6_DFkrB.webp)

`line.style_arrow_left`

![line_style_arrow_left](https://www.tradingview.com/pine-script-docs/_astro/LinesAndBoxes-LineStyles-arrow_left.CASIwsfy_Z1JIiS0.webp)

`line.style_arrow_right`

![line_style_arrow_right](https://www.tradingview.com/pine-script-docs/_astro/LinesAndBoxes-LineStyles-arrow_right.Ch2Ohee9_C6Kmb.webp)

`line.style_arrow_both`

![line_style_arrow_both](https://www.tradingview.com/pine-script-docs/_astro/LinesAndBoxes-LineStyles-arrow_both.CDMgsUYf_Z1hzmym.webp)

Note that:

-   *Polylines* can also use any of these variables as their `line_style` value. See the [Creating polylines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#creating-polylines) section of this page.

### [Reading line values](https://www.tradingview.com/#reading-line-values)

The `line.*` namespace includes *getter* functions, which allow a script to retrieve values from a [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) object for further use:

-   [line.get\_x1()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_x1) and [line.get\_x2()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_x2) respectively get the first and second x-coordinate from the `id` line. Whether the value returned represents a bar index or time value depends on the line’s `xloc` property.
-   [line.get\_y1()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_y1) and [line.get\_y2()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_y2) respectively get the `id` line’s first and second y-coordinate.
-   [line.get\_price()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_price) retrieves the price (y-coordinate) from a line `id` at a specified `x` value, including at bar indices outside the line’s start and end points. This function is only compatible with lines that use [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index) as the `xloc` value.

The script below draws a new line upon the onset of a rising or falling price pattern forming over `length` bars. It uses the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword to declare the `directionLine` variable on the first chart bar. The line reference assigned to `directionLine` persists over subsequent bars until the `newDirection` condition occurs, in which case the script assigns a creates a new line with [line.new](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) and assigns that line’s reference to the variable.

On every bar, the script calls the [line.get\_y2()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_y2), [line.get\_y1()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_y1), [line.get\_x2()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_x2), and [line.get\_x1()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_x1) getters as [methods](https://www.tradingview.com/pine-script-docs/language/methods/) to retrieve values from the current line referenced by `directionLine` and calculate its slope, then uses the result to determine the color of each drawing and plot. The script retrieves an extended value of the current line from *beyond* its second point using [line.get\_price()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_price) and [plots](https://www.tradingview.com/pine-script-docs/visuals/plots/) the returned value on the chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Lines-Reading-line-values-1.C9ypOdeZ_Gv53Q.webp)

Note that:

-   This example calls the second overload of the [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) function, which uses `x1`, `y1`, `x2`, and `y2` parameters to define the start and end points of the line. The `x1` value is `length` bars behind the current [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index), and the `y1` value is the [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3) value at that index. The `x2` and `y2` in the function call use the current bar’s [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index) and [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3) values.
-   The [line.get\_price()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.get_price) function call treats the `directionLine` as though it extends infinitely, regardless of its `extend` property.
-   The script only displays approximately the last 50 lines on the chart, but the [plot](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) of extrapolated values spans throughout the chart’s history.

### [Cloning lines](https://www.tradingview.com/#cloning-lines)

Scripts can clone a line `id` and all its properties with the [line.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.copy) function. Any changes to the copied line instance do not affect the original.

For example, this script creates a horizontal line at the the bar’s [open](https://www.tradingview.com/pine-script-reference/v6/#var_open) price once every `length` bars, which it assigns to a `mainLine` variable. On all other bars, it creates a `copiedLine` using [line.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.copy) and calls `line.set_*()` functions to [modify](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#modifying-lines) its properties. As we see below, altering the `copiedLine` does not affect the `mainLine` in any way:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Lines-Cloning-lines-1.C-hcIuCO_ZfTxYF.webp)

Note that:

-   The `index` field of the `secondPoint` is `length` bars beyond the current [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index). Since the maximum x-coordinate allowed with [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index) is `bar_index + 500`, we’ve set the `maxval` of the `length` input to 500.

### [Deleting lines](https://www.tradingview.com/#deleting-lines)

To delete a line drawn by a script, use the [line.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.delete) function. This function removes the line instance from the script and its drawing on the chart.

Deleting line instances is often handy when one wants to only keep a specific number of lines on the chart at any given time or conditionally remove drawings as a chart progresses.

For example, this script creates a horizontal line with the `extend` property set to [extend.right](https://www.tradingview.com/pine-script-reference/v6/#var_extend.right) whenever an RSI crosses its EMA.

The script stores all line IDs in a `lines` array that it [uses as a queue](https://www.tradingview.com/pine-script-docs/language/arrays/#using-an-array-as-a-queue) to display only a specified number of lines on the chart. When the size of the [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) exceeds the specified `numberOfLines` value, the script removes the array’s oldest line ID using [array.shift()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.shift) and deletes it with [line.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.delete):

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Lines-Deleting-lines-1.BO7dBacB_Z1bhgfD.webp)

Note that:

-   We declared a `MAX_LINES_COUNT` variable with the “const int” *qualified type*, which the script uses as the `max_lines_count` in the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) function and the `maxval` of the [input.int()](https://www.tradingview.com/pine-script-reference/v6/#fun_input.int) assigned to the `numberOfLines` variable.
-   This example uses the second overload of the [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) function, which specifies `x1`, `y1`, `x2`, and `y2` coordinates independently.

### [Filling the space between lines](https://www.tradingview.com/#filling-the-space-between-lines)

Scripts can *fill* the space between two [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) drawings by creating a [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) object that references them with the [linefill.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_linefill.new) function. Linefills automatically determine their fill boundaries using the properties from the `line1` and `line2` IDs that they reference.

For example, this script calculates a simple linear regression channel. On the first chart bar, the script declares the `basisLine`, `upperLine`, and `lowerLine` variables to reference the channel’s [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) IDs, then it makes two [linefill.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_linefill.new) calls to create [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) objects that fill the upper and lower portions of the channel. The first [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) fills the space between the `basisLine` and the `upperLine`, and the second fills the space between the `basisLine` and `lowerLine`.

The script updates the coordinates of the lines across subsequent bars. However, notice that the script never needs to update the linefills declared on the first bar. They automatically update their fill regions based on the coordinates of their assigned lines:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Filling-the-space-between-lines-1.BXRTQC1Z_ZJxot8.webp)

To learn more about the [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill) type, see [this](https://www.tradingview.com/pine-script-docs/visuals/fills/#line-fills) section of the [Fills](https://www.tradingview.com/pine-script-docs/visuals/fills/) page.

## [Boxes](https://www.tradingview.com/#boxes)

The built-ins in the `box.*` namespace create and manage [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) objects:

-   The [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) function creates a new box.
-   The `box.set_*()` functions modify box properties.
-   The `box.get_*()` functions retrieve values from a box instance.
-   The [box.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.copy) function clones a box instance.
-   The [box.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.delete) function deletes a box instance.
-   The [box.all](https://www.tradingview.com/pine-script-reference/v6/#var_box.all) variable references a read-only [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) containing the IDs of all boxes displayed by the script. The array’s size depends on the `max_boxes_count` of the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) or [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration statement and the number of boxes the script has drawn.

As with [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), users can call `box.set_*()`, `box.get_*()`, [box.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.copy), and [box.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.delete) built-ins as functions or [methods](https://www.tradingview.com/pine-script-docs/language/methods/).

### [Creating boxes](https://www.tradingview.com/#creating-boxes)

The [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) function creates a new [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) object to display on the chart. It has the following signatures:

This function’s first overload includes the `top_left` and `bottom_right` parameters, which accept [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) objects representing the top-left and bottom-right corners of the box, respectively. The function copies the information from these [chart points](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) to set the coordinates of the box’s corners. Whether it uses the `index` or `time` fields of the `top_left` and `bottom_right` points as x-coordinates depends on the function’s `xloc` value.

The second overload specifies `left`, `top`, `right`, and `bottom` edges of the box. The `left` and `right` parameters accept [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) values specifying the box’s left and right x-coordinates, which can be bar index or time values depending on the `xloc` value in the function call. The `top` and `bottom` parameters accept [float](https://www.tradingview.com/pine-script-reference/v6/#type_float) values representing the box’s top and bottom y-coordinates.

The function’s additional parameters are identical in both overloads:

`border_color`

Specifies the color of all four of the box’s borders. The default is [color.blue](https://www.tradingview.com/pine-script-reference/v6/#var_color.blue).

`border_width`

Specifies the width of the borders, in pixels. Its default value is 1.

`border_style`

Specifies the style of the borders, which can be any of the options in the [Box styles](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#box-styles) section of this page.

`extend`

Determines whether the box’s borders extend infinitely beyond the left or right x-coordinates. It accepts one of the following values: [extend.left](https://www.tradingview.com/pine-script-reference/v6/#var_extend.left), [extend.right](https://www.tradingview.com/pine-script-reference/v6/#var_extend.right), [extend.both](https://www.tradingview.com/pine-script-reference/v6/#var_extend.both), or [extend.none](https://www.tradingview.com/pine-script-reference/v6/#var_extend.none) (default).

`xloc`

Determines whether the left and right edges of the box use bar index or time values as x-coordinates. The default is [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index).

In the first overload, an `xloc` value of [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index) means that the function will use the `index` fields of the `top_left` and `bottom_right` chart points, and an `xloc` value of [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_time) means that it will use their `time` fields.

In the second overload, using an `xloc` value of [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index) means the function treats the `left` and `right` values as bar indices, and [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_time) means it will treat them as timestamps.

When the specified x-coordinates represent *bar index* values, it’s important to note that the minimum x-coordinate allowed is `bar_index - 10000`. For larger offsets, one can use [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_time).

`bgcolor`

Specifies the background color of the space inside the box. The default value is [color.blue](https://www.tradingview.com/pine-script-reference/v6/#var_color.blue).

`text`

The text to display inside the box. By default, its value is an empty string.

`text_size`

Specifies the size of the text within the box. It accepts both “int” size values and “string” `size.*` constants. The “int” size can be any positive integer. The `size.*` constants and their equivalent “int” sizes are: [size.auto](https://www.tradingview.com/pine-script-reference/v6/#var_size.auto) (0), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#var_size.tiny) (8), [size.small](https://www.tradingview.com/pine-script-reference/v6/#var_size.small) (10), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#var_size.normal) (14), [size.large](https://www.tradingview.com/pine-script-reference/v6/#var_size.large) (20), and [size.huge](https://www.tradingview.com/pine-script-reference/v6/#var_size.huge) (36). The default value is [size.auto](https://www.tradingview.com/pine-script-reference/v6/#var_size.auto).

`text_color`

Controls the color of the text. Its default is [color.black](https://www.tradingview.com/pine-script-reference/v6/#var_color.black).

`text_halign`

Specifies the horizontal alignment of the text within the box’s boundaries. It accepts one of the following: [text.align\_left](https://www.tradingview.com/pine-script-reference/v6/#var_text.align_left), [text.align\_right](https://www.tradingview.com/pine-script-reference/v6/#var_text.align_right), or [text.align\_center](https://www.tradingview.com/pine-script-reference/v6/#var_text.align_center) (default).

`text_valign`

Specifies the vertical alignment of the text within the box’s boundaries. It accepts one of the following: [text.align\_top](https://www.tradingview.com/pine-script-reference/v6/#var_text.align_top), [text.align\_bottom](https://www.tradingview.com/pine-script-reference/v6/#var_text.align_bottom), or [text.align\_center](https://www.tradingview.com/pine-script-reference/v6/#var_text.align_center) (default).

`text_wrap`

Determines whether the box will wrap the text within it. If its value is [text.wrap\_auto](https://www.tradingview.com/pine-script-reference/v6/#var_text.wrap_auto), the box wraps the text to ensure it does not span past its vertical borders. It also clips the wrapped text when it extends past the bottom. If the value is [text.wrap\_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.wrap_none), the box displays the text on a single line that can extend beyond its borders. The default is [text.wrap\_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.wrap_none).

`text_font_family`

Defines the font family of the box’s text. Using [font.family\_default](https://www.tradingview.com/pine-script-reference/v6/#var_font.family_default) displays the box’s text with the system’s default font. The [font.family\_monospace](https://www.tradingview.com/pine-script-reference/v6/#var_font.family_monospace) displays the text in a monospace format. The default value is [font.family\_default](https://www.tradingview.com/pine-script-reference/v6/#var_font.family_default).

`force_overlay`

If `true`, the drawing will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is `false`.

`text_formatting`

Specifies the formatting of the box’s text. Using [text.format\_none](https://www.tradingview.com/pine-script-reference/v6/#const_text.format_none) displays the text with no special formatting. This parameter also accepts the arguments [text.format\_bold](https://www.tradingview.com/pine-script-reference/v6/#const_text.format_bold) or [text.format\_italic](https://www.tradingview.com/pine-script-reference/v6/#const_text.format_italic). Using `text.format_bold + text.format_italic` applies both formats together to display text that is both bold and italicized. The default value is [text.format\_none](https://www.tradingview.com/pine-script-reference/v6/#const_text.format_none).

Let’s write a simple script to display boxes on a chart. The example below draws a box projecting each bar’s [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) and [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) values from the horizontal center of the current bar to the center of the next available bar.

On each bar, the script creates `topLeft` and `bottomRight` points via [chart.point.now()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.now) and [chart.point.from\_index()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.from_index), then calls [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) to construct a new box and display it on the chart. It also highlights the background on the unconfirmed chart bar using [bgcolor()](https://www.tradingview.com/pine-script-reference/v6/#fun_bgcolor) to indicate that it redraws that box until the bar’s last update:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Boxes-Creating-boxes-1.BfHkiDpJ_2qyzFB.webp)

Note that:

-   The `bottomRight` point’s `index` field is one bar greater than the `index` in the `topLeft`. If the x-coordinates of the corners were equal, the script would draw a vertical line at the horizontal center of each bar, resembling the example in this page’s [Creating lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#creating-lines) section.
-   Similar to [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), if the `topLeft` and `bottomRight` contained identical coordinates, the box wouldn’t display on the chart since there would be no space between them to draw. However, its ID would still exist.
-   This script only displays approximately the last 50 boxes on the chart, as we have not specified a `max_boxes_count` in the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) function call.

### [Modifying boxes](https://www.tradingview.com/#modifying-boxes)

Multiple *setter* functions exist in the `box.*` namespace, allowing scripts to modify the properties of [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) objects:

-   [box.set\_top\_left\_point()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_top_left_point) and [box.set\_bottom\_right\_point()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_bottom_right_point) respectively update the top-left and bottom-right coordinates of the `id` box using information from the specified `point`.
-   [box.set\_left()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_left) and [box.set\_right()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_right) set the left or right x-coordinate of the `id` box to a new `left/right` value, which can be a bar index or time value depending on the box’s `xloc` property.
-   [box.set\_top()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_top) and [box.set\_bottom()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_bottom) set the top or bottom y-coordinate of the `id` box to a new `top/bottom` value.
-   [box.set\_lefttop()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_lefttop) sets the `left` and `top` coordinates of the `id` box, and [box.set\_rightbottom()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_rightbottom) sets its `right` and `bottom` coordinates.
-   [box.set\_xloc()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_xloc) sets the `xloc` property of the `id` box and updates its x-coordinates to new `left` and `right` values, which represent bar index or time values accordingly.
-   [box.set\_border\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_border_color), [box.set\_border\_width()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_border_width) and [box.set\_border\_style()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_border_style) respectively update the `color`, `width`, and `style` of the `id` box’s border.
-   [box.set\_extend()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_extend) sets the horizontal `extend` property of the `id` box.
-   [box.set\_bgcolor()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_bgcolor) sets the color of the space inside the `id` box to a new `color`.
-   [box.set\_text()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_text), [box.set\_text\_size()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_text_size), [box.set\_text\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_text_color), [box.set\_text\_halign()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_text_halign), [box.set\_text\_valign()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_text_valign), [box.set\_text\_wrap()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_text_wrap), [box.set\_text\_font\_family()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_text_font_family), and [box.set\_text\_formatting()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_text_formatting) update the `id` box’s text-related properties.

As with setter functions in the `line.*` namespace, all box setters modify the `id` box directly without returning a value, and each setter function accepts “series” arguments.

This example uses boxes to visualize the ranges of upward and downward bars with the highest [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume) over a user-defined `timeframe`. When the script detects a new bar on the specified timeframe with [timeframe.change()](https://www.tradingview.com/pine-script-reference/v6/#fun_timeframe.change), it assigns new boxes to the `upBox` and `downBox` variables, resets the `upVolume` and `downVolume` values, and highlights the chart background.

When an upward or downward bar’s [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume) exceeds the `upVolume` or `downVolume`, the script updates the volume-tracking variables and calls [box.set\_top\_left\_point()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_top_left_point) and [box.set\_bottom\_right\_point()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_bottom_right_point) to update the `upBox` or `downBox` coordinates. The setters use the information from the [chart points](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) created with [chart.point.now()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.now) and [chart.point.from\_time()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.from_time) to project that bar’s [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) and [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) values from the current time to the closing time of the specified timeframe:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Boxes-Modifying-boxes-1.Bj141v5c_297ln.webp)

Note that:

-   The [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) function call contains `max_boxes_count = 100`, meaning the script will preserve the last 100 boxes on the chart.
-   We utilized *both overloads* of [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) in this example. On the first bar of the `timeframe`, the script calls the first overload for the `upBox` when the bar is rising, and it calls that overload for the `downBox` when the bar is falling. It uses the second overload to assign a new box with [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values to the other box variable on that bar.

### [Box styles](https://www.tradingview.com/#box-styles)

Users can include one of the following `line.style_*` variables in their [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) or [box.set\_border\_style()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_border_style) function calls to set the border styles of boxes drawn by their scripts:

---

Argument

Box

`line.style_solid`

![box_style_solid](https://www.tradingview.com/pine-script-docs/_astro/box.style_solid.DpZnFQGZ_2oQNCW.webp)

`line.style_dotted`

![box_style_dotted](https://www.tradingview.com/pine-script-docs/_astro/box.style_dotted.DQk4-fDM_Z23lye8.webp)

`line.style_dashed`

![box_style_dashed](https://www.tradingview.com/pine-script-docs/_astro/box.style_dashed.BezJLOhC_Z1FMPte.webp)

### [Reading box values](https://www.tradingview.com/#reading-box-values)

The `box.*` namespace features *getter* functions that allow scripts to retrieve coordinate values from a box instance:

-   [box.get\_left()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.get_left) and [box.get\_right()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.get_right) respectively get the x-coordinates of the left and right edges of the `id` box. Whether the value returned represents a bar index or time value depends on the box’s `xloc` property.
-   [box.get\_top()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.get_top) and [box.get\_bottom()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.get_bottom) respectively get the top and bottom y-coordinates of the `id` box.

The example below draws boxes to visualize hypothetical price ranges over a period of `length` bars. At the start of each new period, it uses the average candle range multiplied by the `scaleFactor` input to calculate the corner points of a box centered at the [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2) price with an `initialRange` height. After drawing the first box, it creates `numberOfBoxes - 1` new boxes inside a [for](https://www.tradingview.com/pine-script-reference/v6/#kw_for) loop.

Within each loop iteration, the script gets the `lastBoxDrawn` reference by retrieving the last element from the read-only [box.all](https://www.tradingview.com/pine-script-reference/v6/#var_box.all) array, then calls [box.get\_top()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.get_top) and [box.get\_bottom()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.get_bottom) to get the y-coordinates of the referenced box. It uses these values to calculate the coordinates for a new box that’s `scaleFactor` times taller than the previous:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Boxes-Reading-box-values-1.BjHiyYzc_1hj7GF.webp)

Note that:

-   The [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) function call uses `max_boxes_count = 500`, meaning the script can display up to 500 boxes on the chart.
-   Each drawing has a `right` index `length` bars beyond the `left` index. Since the x-coordinates of these drawings can be up to 500 bars into the future, we’ve set the `maxval` of the `length` input to 500.
-   On each new period, the script uses randomized [color.rgb()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.rgb) values for the `border_color` and `bgcolor` of the boxes.
-   Each [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) call copies the coordinates from the [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) objects assigned to the `topLeft` and `bottomRight` variables, which is why the script can modify their `price` fields on each loop iteration without affecting the other boxes.

### [Cloning boxes](https://www.tradingview.com/#cloning-boxes)

To clone a specific box `id`, use [box.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.copy). This function copies the box and its properties. Any changes to the copied box do not affect the original.

For example, this script declares an `originalBox` variable on the first bar and assigns a new box reference to it once every `length` bars. On other bars, it uses [box.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.copy) to create a copy of the box, assigns that copy to the `copiedBox` variable, then calls `box.set_*()` functions to [modify](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#modifying-boxes) the copy’s properties. As shown on the chart below, changes to the copied box do not modify the box referenced by `originalBox`:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Boxes-Cloning-boxes-1.C3LhZvV5_2sfgJn.webp)

### [Deleting boxes](https://www.tradingview.com/#deleting-boxes)

To delete boxes drawn by a script, use [box.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.delete). As with `*.delete()` functions in other drawing namespaces, this function is handy for conditionally removing boxes or maintaining a specific number of boxes on the chart.

This example displays boxes representing periodic cumulative volume values. The script [creates](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#creating-boxes) a new box ID and stores it in a `boxes` array once every `length` bars. If the array’s size exceeds the `numberOfBoxes` value, the script removes the oldest box from the array using [array.shift()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.shift) and deletes it using [box.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.delete).

On other bars, it accumulates [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume) over each period by [modifying](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#modifying-boxes) the `top` property of the last box in the `boxes` array. The script then uses [\`for\` loops](https://www.tradingview.com/pine-script-docs/language/loops/#for-loops) to find the `highestTop` of all the array’s boxes and set the `bgcolor` of each box with a gradient color created using [color.from\_gradient()](https://www.tradingview.com/pine-script-reference/v6/#fun_color.from_gradient) based on its [box.get\_top()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.get_top) value relative to the `highestTop`:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Boxes-Deleting-boxes-1.CnAZt6YV_ZXP4os.webp)

Note that:

-   At the top of the code, we’ve declared a `MAX_BOXES_COUNT` variable with the “const int” *qualified type*. We use this value as the `max_boxes_count` in the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) function and the maximum possible value of the `numberOfBoxes` input.
-   This script uses the second overload of the [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) function, which specifies the box’s `left`, `top`, `right`, and `bottom` coordinates separately.
-   We’ve included [format.volume](https://www.tradingview.com/pine-script-reference/v6/#var_format.volume) as the `format` argument in the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) call, which tells the script that the y-axis of the chart pane represents *volume* values. Each box also displays its `top` coordinate as volume-formatted text.

## [Polylines](https://www.tradingview.com/#polylines)

Pine Script polylines are **advanced** drawings that sequentially connect the coordinates from an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) of [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) instances using straight or *curved* line segments.

These powerful drawings can connect up to 10,000 points at any available location on the chart, allowing scripts to draw custom series, polygons, and other complex geometric formations that are otherwise difficult or impossible to draw using [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) or [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) objects.

The `polyline.*` namespace features the following built-ins for creating and managing [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) objects:

-   The [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) function creates a new polyline instance.
-   The [polyline.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.delete) function deletes an existing polyline instance.
-   The [polyline.all](https://www.tradingview.com/pine-script-reference/v6/#var_polyline.all) variable references a read-only [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) containing the IDs of all polylines displayed by the script. The array’s size depends on the `max_polylines_count` of the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) or [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration statement and the number of polylines drawn by the script.

Unlike [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines) or [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes), polylines do not have functions for modification or reading their properties. To redraw a polyline on the chart, one can *delete* the existing instance and *create* a new polyline with the desired changes.

### [Creating polylines](https://www.tradingview.com/#creating-polylines)

The [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) function creates a new [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) instance to display on the chart. It has the following signature:

The following eight parameters affect the behavior of a polyline drawing:

`points`

Accepts an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) of [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) objects that determine the coordinates of each point in the polyline. The drawing connects the coordinates from each element in the [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) sequentially, starting from the *first*. Whether the polyline uses the `index` or `time` field from each [chart point](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) for its x-coordinates depends on the `xloc` value in the function call.

`curved`

Specifies whether the drawing uses curved line segments to connect each [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) in the `points` array. The default value is `false`, meaning it uses straight line segments.

`closed`

Controls whether the polyline will connect the last [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) in the `points` array to the first, forming a *closed polyline*. The default value is `false`.

`xloc`

Specifies which field from each [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) in the `points` array the polyline uses for its x-coordinates. When its value is [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index), the function uses the `index` fields to create the polyline. When its value is [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_time), the function uses the `time` fields. The default value is [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index).

`line_color`

Specifies the color of all line segments in the polyline drawing. The default is `color.blue`.

`fill_color`

Controls the color of the closed space filled by the polyline drawing. Its default value is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

`line_style`

Specifies the style of the polyline, which can be any of the available options in the [Line styles](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#line-styles) section of this page. The default is [line.style\_solid](https://www.tradingview.com/pine-script-reference/v6/#var_line.style_solid).

`line_width`

Specifies the width of the polyline, in pixels. The default value is 1.

`force_overlay`

If `true`, the drawing will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is `false`.

This script demonstrates a simple example of drawing a polyline on the chart. It uses [array.push](https://www.tradingview.com/pine-script-reference/v6/#fun_array.push) to push the reference of a new [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object with an alternating `price` value into a `points` array and colors the background with [bgcolor()](https://www.tradingview.com/pine-script-reference/v6/#fun_bgcolor) once every `length` bars.

On the last confirmed historical bar, where [barstate.islastconfirmedhistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islastconfirmedhistory) is `true`, the script creates a new polyline with [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new). The polyline drawing passes through the coordinates of each [chart point](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) in the `points` array in order, starting from the first point:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Polylines-Creating-polylines-1.trunruUb_1O2zpI.webp)

Note that:

-   This script uses only *one* polyline to connect each [chart point](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) from the [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) with straight line segments, and this drawing spans throughout the available chart data, starting from the first bar.
-   While one can achieve a similar effect using [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), doing so would require a new [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) instance on each occurrence of the `newPoint` condition, and such a drawing would be limited to a maximum of 500 line segments. This single unclosed polyline drawing, on the other hand, can contain up to 9,999 line segments.

#### [Curved drawings](https://www.tradingview.com/#curved-drawings)

Polylines can draw *curves* that are otherwise impossible to produce with [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines) or [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes). When enabling the `curved` parameter of the [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) function, the resulting polyline interpolates *nonlinear* values between the coordinates from each [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) in its [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) of `points` to generate a curvy effect.

For instance, the “Oscillating polyline” script in our previous example uses *straight* line segments to produce a drawing resembling a triangle wave, meaning a waveform that zig-zags between its peaks and valleys. If we set the `curved` parameter in the [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) call from that example to `true`, the resulting drawing would connect the points using *curved* segments, producing a smooth, nonlinear shape similar to a sine wave:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Polylines-Creating-polylines-Curved-drawings-1.BWGXS3tj_10tSGQ.webp)

Notice that in this example, the smooth curves have relatively consistent behavior, and no portion of the drawing extends past its defined coordinates, which is not always the case when drawing curved polylines. The data used to construct a polyline heavily impacts the smooth, piecewise function it interpolates between its points. In some cases, the interpolated curve *can* reach beyond its actual coordinates.

Let’s add some variation to the [chart points](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) in our example’s `points` array to demonstrate this behavior. In the version below, the script multiplies `yValue` by a pseudorandom value in each [chart.point.now()](https://www.tradingview.com/pine-script-reference/v6/#fun_chart.point.now) call.

To visualize the behavior, this script also creates a horizontal [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) at the `price` value from each [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) instance in the `points` array, and it displays another polyline connecting the same points with straight line segments. As we see on the chart, both polylines pass through all coordinates from the `points` array. However, the curvy polyline occasionally reaches *beyond* the vertical boundaries indicated by the horizontal [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), whereas the polyline drawn using straight segments does not:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Polylines-Creating-polylines-Curved-drawings-2.Bh30lTw9_2uiiOc.webp)

#### [Closed shapes](https://www.tradingview.com/#closed-shapes)

Since a single polyline can contain numerous straight or curved line segments, and the `closed` parameter allows the drawing to connect the coordinates from the first and last [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) in its [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) of `points`, programmers can use polylines to draw many different types of closed polygonal shapes.

Let’s draw some polygons in Pine. The following script periodically draws randomized polygons centered at [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2) price values.

On each occurrence of the `newPolygon` condition, the script clears the `points` array with [array.clear()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.clear), calculates `numberOfSides` and `rotationOffset` values based on values from [math.random()](https://www.tradingview.com/pine-script-reference/v6/#fun_math.random) calls, then uses a [\`for\` loop](https://www.tradingview.com/pine-script-docs/language/loops/#for-loops) to push `numberOfSides` new [chart points](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) into the [array](https://www.tradingview.com/pine-script-reference/v6/#type_array). The chart points contain stepped coordinates from an elliptical path with `xScale` and `yScale` semi-axes. The script draws the polygon by connecting each point from the `points` array using a *closed polyline* with straight line segments:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Polylines-Creating-polylines-Closed-shapes-1.DX7VAEme_ZOQPTt.webp)

Note that:

-   This example shows the last ~50 polylines on the chart, as we have not specified a `max_polylines_count` value in the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) function call.
-   The `yScale` calculation multiplies an [input.float()](https://www.tradingview.com/pine-script-reference/v6/#fun_input.float) by `ta.atr(2)` to adapt the vertical scale of the drawings to recent price ranges.
-   The resulting polygons have a maximum width of twice the horizontal semi-axis (`2 * xScale`), rounded to the nearest integer. The `newPolygon` condition uses this value to prevent the polygon drawings from overlapping.
-   The script rounds the `xValue` calculation to the nearest integer because the `index` field of a [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) only accepts an [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) value, as the x-axis of the chart does not include fractional bar indices.

### [Deleting polylines](https://www.tradingview.com/#deleting-polylines)

To delete a specific polyline, use [polyline.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.delete). This function removes the [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) object from the script and its drawing on the chart.

As with other drawing objects, we can use [polyline.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.delete) to maintain a specific number of polyline drawings or conditionally remove drawings from a chart.

For example, the script below periodically draws approximate arithmetic spirals and stores their polyline references in an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array), which it [uses as a queue](https://www.tradingview.com/pine-script-docs/language/arrays/#using-an-array-as-a-queue) to manage the number of drawings it displays.

When the `newSpiral` condition occurs, the script creates a `points` array and adds [chart points](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) within a [\`for\` loop](https://www.tradingview.com/pine-script-docs/language/loops/#for-loops). On each loop iteration, it calls the `spiralPoint()` [user-defined function](https://www.tradingview.com/pine-script-docs/language/user-defined-functions/) to create a new [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) containing stepped values from an elliptical path that grows with respect to the `angle` value. The script then creates a randomly colored *curved polyline* connecting the coordinates from the `points` and pushes its reference into the `polylines` array.

When the array’s size exceeds the `numberOfSpirals` value, the script removes the oldest polyline reference using [array.shift()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.shift) and deletes the object using [polyline.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.delete):

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Polylines-Deleting-polylines-1.CAlL6dPB_1NJJpi.webp)

Note that:

-   We declared a `MAX_POLYLINES_COUNT` global variable with a constant value of 100. The script uses this constant as the `max_polylines_count` value in the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) function and the `maxval` of the `numberOfSpirals` input.
-   As with our “N-sided polygons” example in the [previous section](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#closed-shapes), we round the calculation of x-coordinates to the nearest integer since the `index` field of a [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) can only accept an [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) value.
-   Despite the smooth appearance of the drawings, each polyline’s `points` array only contains *four* [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) objects per spiral rotation. Since the [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) call includes `curved = true`, each polyline uses *smooth curves* to connect their `points`, producing a visual approximation of the spiral’s actual curvature.
-   The width of each spiral is approximately `4 * math.pi * rotations * xScale`, rounded to the nearest integer. We use this value in the `newSpiral` condition to space each drawing and prevent overlaps.

### [Redrawing polylines](https://www.tradingview.com/#redrawing-polylines)

It may be desirable in some cases to change a polyline drawing throughout a script’s execution. While the `polyline.*` namespace does not contain built-in setter functions, we can *redraw* polylines referenced by variables or [collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) by *deleting* the existing polylines and assigning *new instances* with the desired changes.

The following example uses [polyline.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.delete) and [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new) calls to update the value of a polyline variable.

This script draws closed polylines that connect the open, high, low, and close points of periods containing `length` bars. It creates a `currentDrawing` variable on the first bar and assigns a polyline reference to it on every chart bar. It uses the `openPoint`, `highPoint`, `lowPoint`, and `closePoint` variables to reference [chart points](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) that track the period’s developing OHLC values. As new values emerge, the script assigns new [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) objects to the variables, collects them in an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) using [array.from()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from), then creates a new polyline connecting the coordinates from the array’s points with [polyline.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_polyline.new).

When the `newPeriod` condition is `false` (i.e., the current period is not complete), the script [deletes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#deleting-polylines) the polyline referenced by the `currentDrawing` variable before [creating a new one](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#creating-polylines), resulting in a dynamic drawing that changes over the developing period:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Polylines-Redrawing-polylines-1.CzU1g71o_2i3aBU.webp)

## [Realtime behavior](https://www.tradingview.com/#realtime-behavior)

[Lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes), and [polylines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#polylines) are subject to both *commit* and *rollback* actions, which affect the behavior of a script when it executes on a realtime bar. See the page on Pine Script’s [Execution model](https://www.tradingview.com/pine-script-docs/language/execution-model/).

This script demonstrates the effect of rollback when it executes on the realtime, *unconfirmed* chart bar:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Realtime-behavior-1.CJQjybQE_1WvIDG.webp)

The [line.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new) call in this example creates a new [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) ID on each iteration when values change on the unconfirmed bar. The script automatically deletes the objects created on each change in that bar because of the *rollback* before each iteration. It only *commits* the last line created before the bar closes, and that [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) instance is the one that persists on the confirmed bar.

## [Limitations](https://www.tradingview.com/#limitations)

### [Total number of objects](https://www.tradingview.com/#total-number-of-objects)

[Lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes), and [polylines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#polylines) consume server resources, which is why there are limits on the total number of drawings per script. When a script creates more drawing objects than the allowed limit, the Pine Script runtime automatically deletes the oldest ones in a process referred to as *garbage collection*.

A single script can contain up to 500 lines, 500 boxes, and 100 polylines. Users can control the garbage collection limits by specifying the `max_lines_count`, `max_boxes_count`, and `max_polylines_count` values in their script’s [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) or [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration statement.

This script demonstrates how garbage collection works in Pine. It creates a new line, box, and polyline on each chart bar. We haven’t specified values for the `max_lines_count`, `max_boxes_count`, or `max_polylines_count` parameters in the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) function call, so the script will maintain the most recent ~50 lines, boxes, and polylines on the chart, as this is the default setting for each parameter:

![image](https://www.tradingview.com/pine-script-docs/_astro/Lines-and-boxes-Limitations-Total-number-of-objects-1.BBu4sL-b_2tzxSR.webp)

Note that:

-   We’ve used TradingView’s “Measure” drawing tool to measure the number of bars covered by the script’s drawing objects.

### [Past and future references with ​`xloc.bar_index`​](https://www.tradingview.com/#past-and-future-references-with-xlocbar_index)

Objects positioned using [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_xloc.bar_index) can contain x-coordinates no further than 500 bars into the future or 10,000 bars into the past.

### [Other contexts](https://www.tradingview.com/#other-contexts)

Scripts cannot use [lines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#lines), [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes), or [polylines](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#polylines) in `request.*()` functions. Instances of these types can use the values from `request.*()` calls, but scripts can only create and draw them in the chart’s context.

This limitation is also why drawing objects will not work when using the `timeframe` parameter in the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) declaration statement.

### [Historical buffer and ​`max_bars_back`​](https://www.tradingview.com/#historical-buffer-and-max_bars_back)

Using [barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime) in combination with drawings may sometimes produce unexpected results. For example, the intention of this script is to ignore all historical bars and draw horizontal lines spanning 300 bars back on *realtime* bars:

However, it will fail at runtime and raise an error. The script fails because it cannot determine the buffer size for historical values of the underlying [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) series. Although the code doesn’t contain the built-in [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) variable, the built-in [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index) uses the [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) series in its inner workings. Therefore, accessing the value of the [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index) from 300 bars back requires the history buffer of the [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) series to be at least 300 bars.

Pine Script includes a mechanism that detects the required historical buffer size automatically in most cases. It works by letting the script access historical values any number of bars back for a limited duration. In this script’s case, using [barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime) to control the drawing of lines prevents it from accessing the historical series, so it cannot infer the required historical buffer size, and the script fails.

The simple solution to this issue is to use the [max\_bars\_back()](https://www.tradingview.com/pine-script-reference/v6/#fun_max_bars_back) function to *explicitly define* the historical buffer of the [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) series before evaluating the [conditional structure](https://www.tradingview.com/pine-script-docs/language/conditional-structures/):

Such issues can be confusing, but they’re quite rare. The Pine Script team hopes to eliminate them over time.
