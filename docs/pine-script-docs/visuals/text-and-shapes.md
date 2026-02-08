---
source: https://www.tradingview.com/pine-script-docs/visuals/text-and-shapes
title: Text and shapes
exported_at: 2026-02-06T10:53:21.478Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Visuals](https://www.tradingview.com/pine-script-docs/visuals/overview) / Text and shapes

# [Text and shapes](https://www.tradingview.com/#text-and-shapes)

## [Introduction](https://www.tradingview.com/#introduction)

Pine Script® features five different ways to display text or shapes on the chart:

-   [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar)
-   [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape)
-   [plotarrow()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotarrow)
-   Labels created with [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new)
-   Tables created with [table.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_table.new) (see [Tables](https://www.tradingview.com/pine-script-docs/visuals/tables/))

Which one to use depends on your needs:

-   Tables can display text in various relative positions on a chart, which do not move as users zoom in or scroll the chart horizontally. Their content is not tethered to bars. In contrast, text displayed with [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar), [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) or [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) is always tethered to a specific bar, so it will move with the bar’s position on the chart. See the page on [Tables](https://www.tradingview.com/pine-script-docs/visuals/tables/) for more information on them.
-   Three elements can display pre-defined shapes: [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape), [plotarrow()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotarrow) and labels created with [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new).
-   [plotarrow()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotarrow) cannot display text, only up or down arrows.
-   [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) and [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) can display non-dynamic text on any bar or all bars of the chart.
-   [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) can only display one character while [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) can display strings, including line breaks.
-   [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) can display a maximum of 500 labels on the chart. Its text **can** contain dynamic text, or “series strings”. Line breaks are also supported in label text.
-   While [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) and [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) can display text at a fixed offset in the past or the future, which cannot change during the script’s execution, each [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) call can use a “series” offset that can be calculated on the fly.

These are a few things to keep in mind concerning Pine Script [strings](https://www.tradingview.com/pine-script-docs/concepts/strings/):

-   Since the `text` parameter in both [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) and [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) require a “const string” argument, it cannot contain values such as prices that can only be known on the bar (“series string”).
-   To include “series” values in text displayed using [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new), they will first need to be converted to strings using [str.tostring()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring).
-   The concatenation operator for strings in Pine is `+`. It is used to join string components into one string, e.g., `msg = "Chart symbol: " + syminfo.tickerid` (where [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid) is a built-in variable that returns the chart’s exchange and symbol information in string format).
-   Characters displayed by all these functions can be Unicode characters, which may include Unicode symbols. See this [Exploring Unicode](https://www.tradingview.com/script/0rFQOCKf-Exploring-Unicode/) script to get an idea of what can be done with Unicode characters.
-   Some functions have parameters that can specify the color, size, font family, and formatting of displayed text. For example, drawing objects like [labels](https://www.tradingview.com/pine-script-docs/concepts/text-and-shapes/#labels), [tables](https://www.tradingview.com/pine-script-docs/concepts/tables/), and [boxes](https://www.tradingview.com/pine-script-docs/concepts/lines-and-boxes/#boxes) support text formatting such as bold, italics, and monospace.
-   Pine scripts display strings using the system default font. The exact font may vary based on the user’s operating system.

This script displays text using the four methods available in Pine Script:

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-Introduction-01.Caf7GxqL_Z22HKK1.webp)

Note that:

-   The method used to display each text string is shown with the text, except for the lime up arrows displayed using [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar), as it can only display one character.
-   Label and table calls can be inserted in conditional structures to control when their are executed, whereas [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) and [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) cannot. Their conditional plotting must be controlled using their first argument, which is a “series bool” whose `true` or `false` value determines when the text is displayed.
-   Numeric values displayed in the table and labels is first converted to a string using [str.tostring()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring).
-   We use the `+` operator to concatenate string components.
-   [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) is designed to display a shape with accompanying text. Its `size` parameter controls the size of the shape, not of the text. We use [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) for its `color` argument so that the shape is not visible.
-   Contrary to other texts, the table text will not move as you scroll or scale the chart.
-   Some text strings contain the 🠇 Unicode arrow (U+1F807).
-   Some text strings contain the `\n` sequence that represents a new line.

## [​`plotchar()`​](https://www.tradingview.com/#plotchar)

This function is useful to display a single character on bars. It has the following syntax:

See the Reference Manual entry for [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) for details on its parameters.

As explained in the [Plotting without affecting the scale](https://www.tradingview.com/pine-script-docs/writing/debugging/#plotting-without-affecting-the-scale) section of our page on [Debugging](https://www.tradingview.com/pine-script-docs/writing/debugging/), the function can be used to display and inspect values in the Data Window or in the indicator values displayed to the right of the script’s name on the chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-Plotchar-01.Bocx9V6g_Z13RLu0.webp)

Note that:

-   The cursor is on the chart’s last bar.
-   The value of [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index) on **that** bar is displayed in indicator values (1) and in the Data Window (2).
-   We use [location.top](https://www.tradingview.com/pine-script-reference/v6/#const_location.top) because the default [location.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_location.abovebar) will put the price into play in the script’s scale, which will often interfere with other plots.

[plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) also works well to identify specific points on the chart or to validate that conditions are `true` when we expect them to be. This example displays an up arrow under bars where [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) and [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume) have all been rising for two bars:

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-Plotchar-02.CP9gwRwQ_cuUlM.webp)

Note that:

-   We use `(na(volume) or ta.rising(volume, 2))` so our script will work on symbols without [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume) data. If we did not make provisions for when there is no [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume) data, which is what `na(volume)` does by being `true` when there is no volume, the `longSignal` variable’s value would never be `true` because `ta.rising(volume, 2)` yields `false` in those cases.
-   We display the arrow in gray when there is no volume, to remind us that all three base conditions are not being met.
-   Because [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) is now displaying a character on the chart, we use `size = size.tiny` to control its size.
-   We have adapted the `location` argument to display the character under bars.

If you don’t mind plotting only circles, you could also use [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) to achieve a similar effect:

This method has the inconvenience that, since there is no relative positioning mechanism with [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) one must shift the circles down using something like [ta.tr](https://www.tradingview.com/pine-script-reference/v6/#var_ta.tr) (the bar’s “True Range”):

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-Plotchar-03.lnUtjJIt_5GDoG.webp)

## [​`plotshape()`​](https://www.tradingview.com/#plotshape)

This function is useful to display pre-defined shapes and/or text on bars. It has the following syntax:

See the Reference Manual entry for [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) for details on its parameters.

Let’s use the function to achieve more or less the same result as with our second example of the previous section:

Note that here, rather than using an arrow character, we are using the `shape.arrowup` argument for the `style` parameter.

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-Plotshape-01.JOPpSRCa_1wGGd4.webp)

It is possible to use different [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) calls to superimpose text on bars. You need to use the newline character sequence, `\n`. The newline needs to be the **last** one in the string for text going up, and the **first** one when you are plotting under the bar and text is going down:

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-Plotshape-02.CuvXGcSI_3Ad17.webp)

The available shapes you can use with the `style` parameter are:

Argument

Shape

With Text

Argument

Shape

With Text

`shape.xcross`

![Plotshape_xcross](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_xcross.CqpTSatD_12B5cN.webp)

![Xcross_with_text](https://www.tradingview.com/pine-script-docs/_astro/Xcross_with_text.CsITFsrT_1pTrdp.webp)

`shape.arrowup`

![Plotshape_arrowup](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_arrowup.CW1yrDMp_Z1rr90M.webp)

![Arrowup_with_text](https://www.tradingview.com/pine-script-docs/_astro/Arrowup_with_text.DZDHU0_8_1FaupX.webp)

`shape.cross`

![Plotshape_cross](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_cross.CKH3VPKx_Z2n6Nlr.webp)

![Cross_with_text](https://www.tradingview.com/pine-script-docs/_astro/Cross_with_text.CtReU8CU_ZIyc6H.webp)

`shape.arrowdown`

![Plotshape_arrowdown](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_arrowdown.B-q2lOyW_Z1DPN2R.webp)

![Arrowdown_with_text](https://www.tradingview.com/pine-script-docs/_astro/Arrowdown_with_text.DjuzMvwv_liley.webp)

`shape.circle`

![Plotshape_circle](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_circle.C1i8wH61_Z1r7VpY.webp)

![Circle_with_text](https://www.tradingview.com/pine-script-docs/_astro/Circle_with_text.WA6whkZO_Z2ss0o7.webp)

`shape.square`

![Plotshape_square](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_square.C0HqeKpT_Z2vP0aj.webp)

![Square_with_text](https://www.tradingview.com/pine-script-docs/_astro/Square_with_text.Cs7f7vtU_ZQ5w6n.webp)

`shape.triangleup`

![Plotshape_triangleup](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_triangleup.DSdn-Z9j_Z1evkl7.webp)

![Triangleup_with_text](https://www.tradingview.com/pine-script-docs/_astro/Triangleup_with_text.QVon6H1r_Z1B8FDq.webp)

`shape.diamond`

![Plotshape_diamond](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_diamond.CPu2rKgV_MWJwF.webp)

![Diamond_with_text](https://www.tradingview.com/pine-script-docs/_astro/Diamond_with_text.CGBBjhsU_1Mzs8I.webp)

`shape.triangledown`

![Plotshape_triangledown](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_triangledown.D3CZ8Iw5_1K890M.webp)

![Triangledown_with_text](https://www.tradingview.com/pine-script-docs/_astro/Triangledown_with_text.BNalFnw6_Z26gke6.webp)

`shape.labelup`

![Plotshape_labelup](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_labelup.BEl-5lc0_Z2kYQOT.webp)

![Labelup_with_text](https://www.tradingview.com/pine-script-docs/_astro/Labelup_with_text.BZCbEuFR_Z1DJ1iU.webp)

`shape.flag`

![Plotshape_flag](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_flag.Cj1OxWfL_1Hh1UW.webp)

![Flag_with_text](https://www.tradingview.com/pine-script-docs/_astro/Flag_with_text.PGNhrE2y_29i1uf.webp)

`shape.labeldown`

![Plotshape_labeldown](https://www.tradingview.com/pine-script-docs/_astro/Plotshape_labeldown.CoBObOmO_Z2sHwUh.webp)

![Labeldown_with_text](https://www.tradingview.com/pine-script-docs/_astro/Labeldown_with_text.lJXVqT03_Z2nweNY.webp)

## [​`plotarrow()`​](https://www.tradingview.com/#plotarrow)

The [plotarrow()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotarrow) function displays up or down arrows of variable length, based on the relative value of the series used in the function’s first argument. It has the following syntax:

See the Reference Manual entry for [plotarrow()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotarrow) for details on its parameters.

The `series` parameter in [plotarrow()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotarrow) is not a “series bool” as in [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) and [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape); it is a “series int/float” and there’s more to it than a simple `true` or `false` value determining when the arrows are plotted. This is the logic governing how the argument supplied to `series` affects the behavior of [plotarrow()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotarrow):

-   `series > 0`: An up arrow is displayed, the length of which will be proportional to the relative value of the series on that bar in relation to other series values.
-   `series < 0`: A down arrow is displayed, proportionally-sized using the same rules.
-   `series == 0 or na(series)`: No arrow is displayed.

The maximum and minimum possible sizes for the arrows (in pixels) can be controlled using the `minheight` and `maxheight` parameters.

Here is a simple script illustrating how [plotarrow()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotarrow) works:

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-Plotarrow-01.KkXXJXUI_Z1LV4X8.webp)

Note how the height of arrows is proportional to the relative size of the bar bodies.

You can use any series to plot the arrows. Here we use the value of the “Chaikin Oscillator” to control the location and size of the arrows:

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-Plotarrow-02.ChRmPIiy_Zb0OYl.webp)

Note that we display the actual “Chaikin Oscillator” in a pane below the chart, so you can see what values are used to determine the position and size of the arrows.

## [Labels](https://www.tradingview.com/#labels)

Labels are only available in v4 and higher versions of Pine Script. They work very differently than [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) and [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape).

Labels are objects, like [lines and boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/), or [tables](https://www.tradingview.com/pine-script-docs/visuals/tables/). Like them, they are referred to using an ID, which acts like a pointer. Label IDs are of “label” type. As with other objects, labels IDs are “time series” and all the functions used to manage them accept “series” arguments, which makes them very flexible.

Labels are advantageous because:

-   They allow “series” values to be converted to text and placed on charts. This means they are ideal to display values that cannot be known before time, such as price values, support and resistance levels, of any other values that your script calculates.
-   Their positioning options are more flexible that those of the `plot*()` functions.
-   They offer more display modes.
-   Contrary to `plot*()` functions, label-handling functions can be inserted in conditional or loop structures, making it easier to control their behavior.
-   You can add tooltips to labels.

One drawback to using labels versus [plotchar()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotchar) and [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) is that you can only draw a limited quantity of them on the chart. The default is ~50, but you can use the `max_labels_count` parameter in your [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) or [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration statement to specify up to 500. Labels, like [lines and boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/), are managed using a garbage collection mechanism which deletes the oldest ones on the chart, such that only the most recently drawn labels are visible.

Your toolbox of built-ins to manage labels are all in the `label` namespace. They include:

-   [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) to create labels.
-   `label.set_*()` functions to modify the properties of an existing label.
-   `label.get_*()` functions to read the properties of an existing label.
-   [label.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.delete) to delete labels
-   The [label.all](https://www.tradingview.com/pine-script-reference/v6/#var_label.all) array which always contains the IDs of all the visible labels on the chart. The array’s size will depend on the maximum label count for your script and how many of those you have drawn. `aray.size(label.all)` will return the array’s size.

### [Creating and modifying labels](https://www.tradingview.com/#creating-and-modifying-labels)

The [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) function creates a new label object on the chart. It has the following signatures:

The difference between the two signatures is how they specify the label’s coordinates on the chart. The first signature uses a `point` parameter, which accepts a [chart point](https://www.tradingview.com/pine-script-docs/language/type-system/#chart-points) object. The second signature uses `x` and `y` parameters, which accept “series int/float” values. For both signatures, the x-coordinate of a label can be either a bar index or time value, depending on the `xloc` property.

The *setter* functions allowing you to change a label’s properties are:

-   [label.set\_x()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_x)
-   [label.set\_y()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_y)
-   [label.set\_xy()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_xy)
-   [label.set\_point()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_point)
-   [label.set\_text()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_text)
-   [label.set\_xloc()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_xloc)
-   [label.set\_yloc()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_yloc)
-   [label.set\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_color)
-   [label.set\_style()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_style)
-   [label.set\_textcolor()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_textcolor)
-   [label.set\_size()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_size)
-   [label.set\_textalign()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_textalign)
-   [label.set\_tooltip()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_tooltip)
-   [label.set\_text\_font\_family()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_text_font_family)
-   [label.set\_text\_formatting()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_text_formatting)

They all have a similar signature. The one for [label.set\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_color) is:

where:

-   `id` is the ID of the label whose property is to be modified.
-   The next parameter is the property of the label to modify. It depends on the setter function used. [label.set\_xy()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_xy) changes two properties, so it has two such parameters.

This is how you can create labels in their simplest form:

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-CreatingLabels-01.BHaO-o78_Y8WYV.webp)

Note that:

-   The label is created with the parameters `x = bar_index` (the index of the current bar, [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index)) and `y = high` (the bar’s [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) value).
-   We do not supply an argument for the function’s `text` parameter. Its default value being an empty string, no text is displayed.
-   No logic controls our [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) call, so labels are created on every bar.
-   Only the last 54 labels are displayed because our [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) call does not use the `max_labels_count` parameter to specify a value other than the ~50 default.
-   Labels persist on bars until your script deletes them using [label.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.delete), or garbage collection removes them.

In the next example we display a label on the bar with the highest [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) value in the last 50 bars:

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-CreatingLabels-02.CaxmDfMG_1vmoqQ.webp)

Note that:

-   We create the label on the first bar only by using the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword to declare the `lbl` variable that contains the label’s ID. The `x`, `y` and `text` arguments in that [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) call are irrelevant, as the label will be updated on further bars. We do, however, take care to use the `color` and `style` we want for the labels, so they don’t need updating later.
-   On every bar, we detect if a new high was found by testing for changes in the value of `hi`
-   When a change in the high value occurs, we update our label with new information. To do this, we use three `label.set*()` calls to change the label’s relevant information. We refer to our label using the `lbl` variable, which contains our label’s ID. The script is thus maintaining the same label throughout all bars, but moving it and updating its information when a new high is detected.

Here we create a label on each bar, but we set its properties conditionally, depending on the bar’s polarity:

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-CreatingLabels-03.ClglPmUL_Z1Jm6jL.webp)

### [Positioning labels](https://www.tradingview.com/#positioning-labels)

Labels are positioned on the chart according to *x* (bars) and *y* (price) coordinates. Five parameters affect this behavior: `x`, `y`, `xloc`, `yloc` and `style`:

`x`

Is either a bar index or a time value. When a bar index is used, the value can be offset in the past or in the future (up to a maximum of 500 bars in the future and 10,000 bars in the past). Past or future offsets can also be calculated when using time values. The `x` value of an existing label can be modified using [label.set\_x()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_x) or [label.set\_xy()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_xy).

`xloc`

Is either [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) (the default) or [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time). It determines which type of argument must be used with `x`. With [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index), `x` must be an absolute bar index. With [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time), `x` must be a UNIX time in milliseconds corresponding to the [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) value of a bar’s [open](https://www.tradingview.com/pine-script-reference/v6/#var_open). The `xloc` value of an existing label can be modified using [label.set\_xloc()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_xloc).

`y`

Is the price level where the label is positioned. It is only taken into account with the default `yloc` value of [yloc.price](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.price). If `yloc` is [yloc.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.abovebar) or [yloc.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.belowbar) then the `y` argument is ignored. The `y` value of an existing label can be modified using [label.set\_y()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_y) or [label.set\_xy()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_xy).

`yloc`

Can be [yloc.price](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.price) (the default), [yloc.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.abovebar) or [yloc.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.belowbar). The argument used for `y` is only taken into account with [yloc.price](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.price). The `yloc` value of an existing label can be modified using [label.set\_yloc()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_yloc).

`style`

The argument used has an impact on the visual appearance of the label and on its position relative to the reference point determined by either the `y` value or the top/bottom of the bar when [yloc.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.abovebar) or [yloc.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.belowbar) are used. The `style` of an existing label can be modified using [label.set\_style()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_style).

These are the available `style` arguments:

Argument

Label

Label with text

Argument

Label

Label with text

`label.style_xcross`

![label_style_xcross](https://www.tradingview.com/pine-script-docs/_astro/label.style_xcross.C9JSUQRE_v14T2.webp)

![label_style_xcross_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_xcross_t.DPHiuTMd_ZArsHs.webp)

`label.style_label_up`

![label_style_label_up](https://www.tradingview.com/pine-script-docs/_astro/label.style_labelup.BwgLLtO1_Z1l1um8.webp)

![label_style_label_up_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_labelup_t.BGJ7MtwJ_xL0VI.webp)

`label.style_cross`

![label_style_cross](https://www.tradingview.com/pine-script-docs/_astro/label.style_cross.rv8J58or_Uz067.webp)

![label_style_cross_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_cross_t.CMucKs6T_ZSh4W0.webp)

`label.style_label_down`

![label_style_label_down](https://www.tradingview.com/pine-script-docs/_astro/label.style_labeldown.BFAq-8ZE_ZIvq7L.webp)

![label_style_label_down_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_labeldown_t.L-NIjl15_k2Tfr.webp)

`label.style_flag`

![label_style_flag](https://www.tradingview.com/pine-script-docs/_astro/label.style_flag.B5SqpJOR_ZNiesK.webp)

![label_style_flag_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_flag_t.Yd9se8TY_ZcPibj.webp)

`label.style_label_left`

![label_style_label_left](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labelleft.CoJwMI_X_ZHLCfA.webp)

![label_style_label_left_t](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labelleft_t.CMNu0DBH_Z1Mtkbi.webp)

`label.style_circle`

![label_style_circle](https://www.tradingview.com/pine-script-docs/_astro/label.style_circle.B1NdiRhT_15VqGC.webp)

![label_style_circle_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_circle_t.DfdC3pj7_ZP9V9R.webp)

`label.style_label_right`

![label_style_label_right](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labelright.DgXGrRa9_ipC7A.webp)

![label_style_label_right_t](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labelright_t.D44pTqgu_2umAQq.webp)

`label.style_square`

![label_style_square](https://www.tradingview.com/pine-script-docs/_astro/label.style_square.CUNIiJ9b_ZlvPE0.webp)

![label_style_square_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_square_t.-OUB179q_Z1BAnvM.webp)

`label.style_label_lower_left`

![label_style_label_lower_left](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labellowerleft.D2hZptp3_ZUxi8P.webp)

![label_style_label_lower_left_t](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labellowerleft_t.Kwxk7klP_Z18eq2A.webp)

`label.style_diamond`

![label_style_diamond](https://www.tradingview.com/pine-script-docs/_astro/label.style_diamond.COncn0Zi_1lDxHq.webp)

![label_style_diamond_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_diamond_t.e7SsTV_d_VN69k.webp)

`label.style_label_lower_right`

![label_style_label_lower_right](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labellowerright.GvDkEi7V_Z2o0oHI.webp)

![label_style_label_lower_right_t](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labellowerright_t.CT8ecmHn_2dYi27.webp)

`label.style_triangleup`

![label_style_triangleup](https://www.tradingview.com/pine-script-docs/_astro/label.style_triangleup.DHU9hA18_19xNp4.webp)

![label_style_triangleup_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_triangleup_t.C6XS8y_c_12VNsS.webp)

`label.style_label_upper_left`

![label_style_label_upper_left](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labelupperleft.DzaMZ6Lm_Z2jdeMW.webp)

![label_style_label_upper_left_t](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labelupperleft_t.jBf41_qj_1z9Nuv.webp)

`label.style_triangledown`

![label_style_triangledown](https://www.tradingview.com/pine-script-docs/_astro/label.style_triangledown.CVD8jP47_AOqWU.webp)

![label_style_triangledown_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_triangledown_t.Ds2S1BfO_hU5ru.webp)

`label.style_label_upper_right`

![label_style_label_upper_right](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labelupperright.Cs_tEjae_1q9D6Y.webp)

![label_style_label_upper_right_t](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labelupperright_t.gHx7FqVU_2jKzoK.webp)

`label.style_arrowup`

![label_style_arrowup](https://www.tradingview.com/pine-script-docs/_astro/label.style_arrowup.Bnnvniie_Zvzaa5.webp)

![label_style_arrowup_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_arrowup_t.CSukCsAU_Z2kIGh6.webp)

`label.style_label_center`

![label_style_label_center](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labelcenter.BDNM-3_M_Z1yvaCH.webp)

![label_style_label_center_t](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-LabelStyles-labelcenter_t.DGjIAaki_VY0Yv.webp)

`label.style_arrowdown`

![label_style_arrowdown](https://www.tradingview.com/pine-script-docs/_astro/label.style_arrowdown.DHUuQ7Xu_Z8bfOV.webp)

![label_style_arrowdown_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_arrowdown_t.BsY5apvs_iNdTw.webp)

`label.style_none`

![label_style_none_t](https://www.tradingview.com/pine-script-docs/_astro/label.style_none_t.iibFInW6_1QhWd.webp)

When using [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time), the `x` value must be a UNIX timestamp in milliseconds. See the page on [Time](https://www.tradingview.com/pine-script-docs/concepts/time/) for more information. The start time of the current bar can be obtained from the [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) built-in variable. The bar time of previous bars is `time[1]`, `time[2]` and so on. Time can also be set to an absolute value with the [timestamp()](https://www.tradingview.com/pine-script-reference/v6/#fun_timestamp) function. You may add or subtract periods of time to achieve relative time offset.

Let’s position a label one day ago from the date on the last bar:

Note that because of varying time gaps and missing bars when markets are closed, the positioning of the label may not always be exact. Time offsets of the sort tend to be more reliable on 24x7 markets.

You can also offset using a bar index for the `x` value, e.g.:

### [Reading label properties](https://www.tradingview.com/#reading-label-properties)

The following *getter* functions are available for labels:

-   [label.get\_x()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.get_x)
-   [label.get\_y()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.get_y)
-   [label.get\_text()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.get_text)

They all have a similar signature. The one for [label.get\_text()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.get_text) is:

where `id` is the label whose text is to be retrieved.

### [Cloning labels](https://www.tradingview.com/#cloning-labels)

The [label.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.copy) function is used to clone labels. Its syntax is:

### [Deleting labels](https://www.tradingview.com/#deleting-labels)

The [label.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.delete) function is used to delete labels. Its syntax is:

To keep only a user-defined quantity of labels on the chart, one could use code like this:

![image](https://www.tradingview.com/pine-script-docs/_astro/TextAndShapes-DeletingLabels-01.CQiqGcEC_ZRD1mW.webp)

Note that:

-   We define a `MAX_LABELS` constant to hold the maximum quantity of labels a script can accommodate. We use that value to set the `max_labels_count` parameter’s value in our [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) call, and also as the `maxval` value in our [input.int()](https://www.tradingview.com/pine-script-reference/v6/#fun_input.int) call to cap the user value.
-   We create a new label when our RSI breaches its highest value of the last 20 bars. Note the offset of `[1]` we use in `if myRSI > ta.highest(myRSI, 20)[1]`. This is necessary. Without it, the value returned by [ta.highest()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.highest) would always include the current value of `myRSI`, so `myRSI` would never be higher than the function’s return value.
-   After that, we delete the oldest label in the [label.all](https://www.tradingview.com/pine-script-reference/v6/#var_label.all) array that is automatically maintained by the Pine Script runtime and contains the ID of all the visible labels drawn by our script. We use the [array.get()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.get) function to retrieve the array element at index zero (the oldest visible label ID). We then use [label.delete()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.delete) to delete the label linked with that ID.

Note that if one wants to position a label on the last bar only, it is unnecessary and inefficent to create and delete the label as the script executes on all bars, so that only the last label remains:

This is the efficient way to realize the same task:

### [Realtime behavior](https://www.tradingview.com/#realtime-behavior)

Labels are subject to both *commit* and *rollback* actions, which affect the behavior of a script when it executes on the realtime bar. See the [Execution model](https://www.tradingview.com/pine-script-docs/language/execution-model/) page to learn more.

This script demonstrates the effect of rollback when running on the realtime bar:

On realtime bars, [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) creates a new label on every script update, but because of the rollback process, the label created on the previous update on the same bar is deleted. Only the last label created before the realtime bar’s close will be committed, and thus persist.

## [Text formatting](https://www.tradingview.com/#text-formatting)

Drawing objects like [labels](https://www.tradingview.com/pine-script-docs/visuals/text-and-shapes/#labels), [tables](https://www.tradingview.com/pine-script-docs/visuals/tables/), and [boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/#boxes) have text-related properties that allow users to customize how an object’s text appears on the chart. Some common properties include the text color, size, font family, and typographic emphasis.

Programmers can set an object’s text properties when initializing it using the [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new), [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new), or [table.cell()](https://www.tradingview.com/pine-script-reference/v6/#fun_table.cell) parameters. Alternatively, they can use the corresponding setter functions, e.g., [label.set\_text\_font\_family()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.set_text_font_family), [table.cell\_set\_text\_color()](https://www.tradingview.com/pine-script-reference/v6/#fun_table.cell_set_text_color), [box.set\_text\_halign()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.set_text_halign), etc.

All three drawing objects have a `text_formatting` parameter, which sets the typographic emphasis to display **bold**, *italicized*, or unformatted text. It accepts the constants [text.format\_bold](https://www.tradingview.com/pine-script-reference/v6/#const_text.format_bold), [text.format\_italic](https://www.tradingview.com/pine-script-reference/v6/#const_text.format_italic), or [text.format\_none](https://www.tradingview.com/pine-script-reference/v6/#const_text.format_none) (no special formatting; default value). It also accepts `text.format_bold + text.format_italic` to display text that is both ***bold and italicized***.

The `size` parameter in [label.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new) and the `text_size` parameter in [box.new()](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new) and [table.cell()](https://www.tradingview.com/pine-script-reference/v6/#fun_table.cell) specify the size of the text displayed in the drawn objects. The parameters accept both “string” `size.*` constants and “int” typographic sizes. A “string” `size.*` constant represents one of six fixed sizing options. An “int” size value can be any positive integer, allowing scripts to replicate the `size.*` values or use other customized sizing.

This table lists the `size.*` constants and their equivalent “int” sizes for [tables](https://www.tradingview.com/pine-script-docs/concepts/tables/), [boxes](https://www.tradingview.com/pine-script-docs/concepts/lines-and-boxes/#boxes), and [labels](https://www.tradingview.com/pine-script-docs/concepts/text-and-shapes/#labels):

“string” constant

”int” `text_size` in tables and boxes

”int” `size` in labels

`size.auto`

0

0

`size.tiny`

8

~7

`size.small`

10

~10

`size.normal`

14

12

`size.large`

20

18

`size.huge`

36

24

The example below creates a [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) and [table](https://www.tradingview.com/pine-script-reference/v6/#type_table) on the last available bar. The label displays a string representation of the current [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) value. The single-cell table displays a string representing the price and percentage difference between the current [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) and [open](https://www.tradingview.com/pine-script-reference/v6/#var_open) values. The label’s text size is defined by a [string input](https://www.tradingview.com/pine-script-docs/concepts/inputs/#string-input) that returns the value of a built-in `size.*` constant, and the table’s text size is defined by an [integer input](https://www.tradingview.com/pine-script-docs/concepts/inputs/#integer-input). Additionally, the script creates a [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) that visualizes the range from the highest to lowest price over the last 20 bars. The box displays custom text, with a constant `text_size` of 19, to show the distance from the [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) value to the current highest or lowest price. The two [Boolean inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/#boolean-input) specify whether all three drawings apply bold and italic text formats to their displayed text:

![image](https://www.tradingview.com/pine-script-docs/_astro/Text-and-shapes-Text-formatting-1.BNSgpIL__1Wx9IL.webp)
