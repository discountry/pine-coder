---
source: https://www.tradingview.com/pine-script-docs/visuals/bar-coloring
title: Bar coloring
exported_at: 2026-02-06T10:53:18.064Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Visuals](https://www.tradingview.com/pine-script-docs/visuals/overview) / Bar coloring

# [Bar coloring](https://www.tradingview.com/#bar-coloring)

The [barcolor()](https://www.tradingview.com/pine-script-reference/v6/#fun_barcolor) function colors bars on the main chart, regardless of whether the script is running in the main chart pane or a separate pane.

The function’s signature is:

The coloring can be conditional because the `color` parameter accepts “series color” arguments.

The following script renders *inside* and *outside* bars in different colors:

![image](https://www.tradingview.com/pine-script-docs/_astro/BarColoring-1.BVBRLjUu_2gjXX.webp)

Note that:

-   The [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) value leaves bars as is.
-   In the [barcolor()](https://www.tradingview.com/pine-script-reference/v6/#fun_barcolor) call, we use embedded [?:](https://www.tradingview.com/pine-script-reference/v6/#op_%7Bquestion%7D%7Bcolon%7D) ternary operator expressions to select the color.
