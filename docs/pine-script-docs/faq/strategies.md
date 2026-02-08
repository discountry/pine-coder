---
source: https://www.tradingview.com/pine-script-docs/faq/strategies
title: Strategies
exported_at: 2026-02-06T10:53:34.267Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [FAQ](https://www.tradingview.com/pine-script-docs/faq) / Strategies

# [Strategies](https://www.tradingview.com/#strategies)

Using Pine Script® strategy scripts, users can test *simulated* trades on historical and realtime data, to backtest and forward test trading systems. Strategies are similar to indicators, but with added capabilities such as placing, modifying, and canceling simulated orders and analyzing their results. Scripts that use the [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) function as their [declaration statement](https://www.tradingview.com/pine-script-docs/language/script-structure/#declaration-statement) gain access to the `strategy.*` namespace, which contains functions and variables for simulating orders and retrieving strategy information.

When a user applies a strategy that uses [order placement commands](https://www.tradingview.com/pine-script-docs/concepts/strategies/#order-placement-and-cancellation) to the chart, the strategy uses the [broker emulator](https://www.tradingview.com/pine-script-docs/concepts/strategies/#broker-emulator) to calculate simulated trades, and displays the results in the [Strategy Tester](https://www.tradingview.com/pine-script-docs/concepts/strategies/#strategy-tester) tab.

Strategies support [various types of orders](https://www.tradingview.com/pine-script-docs/concepts/strategies/#order-types) including market, limit, stop, and stop-limit orders, allowing programmers to simulate different trading scenarios. Strategy order commands can send alerts when [order fill events](https://www.tradingview.com/pine-script-docs/concepts/alerts/#order-fill-events) occur. An *order fill event* is triggered by the broker emulator when it executes a simulated order in realtime.

For a thorough exploration of strategy features, capabilities, and usage, refer to the [Strategies](https://www.tradingview.com/pine-script-docs/concepts/strategies/) section in the User Manual.

## [Strategy basics](https://www.tradingview.com/#strategy-basics)

### [How can I turn my indicator into a strategy?](https://www.tradingview.com/#how-can-i-turn-my-indicator-into-a-strategy)

To convert an indicator to a strategy, begin by replacing the [indicator()](https://www.tradingview.com/pine-script-reference/v6/#fun_indicator) declaration with the [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration. This designates the script as a strategy.

Add [order placement commands](https://www.tradingview.com/pine-script-docs/concepts/strategies/#order-placement-and-cancellation) for simulating orders. Use logical conditions from the initial indicator to trigger the commands in the converted strategy.

The following example includes two scripts: an initial indicator script and a strategy script converted from the indicator. We use a simple RSI oscillator as a momentum indicator to gauge the direction of a market’s momentum, with values above 50 indicating an upward (bullish) trend and values below 50 signaling a downward (bearish) trend:

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Strategy-basics-How-can-i-turn-my-indicator-into-a-strategy-1.gVd2FK1g_2s7IB7.webp)

The initial indicator colors the plot line and the bars on the chart in a lime color when the RSI is greater than 50 and fuchsia when less than 50. We use [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) to plot triangles at the top and bottom of the oscillator on bars where the RSI crosses over or under the 50 level.

In the converted strategy version, we maintain the same RSI crossover and crossunder conditions used in the indicator script. These conditions, which previously only drew the [plotshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_plotshape) triangles, now also trigger entry orders for long and short positions using the [strategy.entry()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.entry) function. A long entry is called when the RSI crosses over 50, and a short entry is initiated when it crosses under 50. A long entry cancels a short trade, and vice-versa.

### [How do I set a basic stop-loss order?](https://www.tradingview.com/#how-do-i-set-a-basic-stop-loss-order)

Stop losses are a risk management method that traders use to limit potential losses. The [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function sets an order to exit a trade once it hits a specified price, thus preventing the loss from exceeding a predetermined amount.

To implement a basic stop loss in Pine Script, use the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function with either the `stop` or the `loss` parameter. The `stop` parameter specifies the *price* for the stop loss order, while the `loss` parameter sets the stop loss a certain number of *ticks* away from the entry order’s price. Similarly, to set a take-profit level, use either the `limit` parameter, specifying the exact price for taking profit, or the `profit` parameter, defining the profit size in ticks from the entry price.

If a [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) call includes both the `stop` *and* `loss` parameters, or both the `limit` *and* `profit` parameters, the function uses the price level that is expected to trigger an exit first.

The following example script uses the tick-based `loss` parameter for long positions and the price-based `stop` parameter for short positions, and plots these stop levels on the chart. The script enters positions on the crossover or crossunder of two simple moving averages.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Strategy-basics-How-do-i-set-a-stop-loss-1.BKHhl7z6_A7KbA.webp)

Note that:

-   In this example, we include `from_entry` arguments in the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) calls so that each exit order closes only open trades with the corresponding entry ID. Without this argument, the exit intended for long positions would apply to both long *and* short positions, and the exit intended for short positions would likewise attempt to close any open position.

For more information, see the entry in the User Manual on [strategy.exit()](https://www.tradingview.com/pine-script-docs/concepts/strategies/#strategyexit).

### [How do I set an advanced stop-loss order?](https://www.tradingview.com/#how-do-i-set-an-advanced-stop-loss-order)

Scripts can use different types of exits that are more advanced than simply closing the position at a predetermined level.

**Bracket orders**

A bracket order is a pair of orders that close the position if price moves far enough in either direction. Scripts can combine a stop-loss and take-profit order within a single [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function call. See the FAQ entry about [bracket orders](https://www.tradingview.com/pine-script-docs/faq/strategies/#how-can-i-configure-a-bracket-order-with-a-specific-risk-to-reward-rr-ratio) for more details.

**Trailing stop losses**

A trailing stop loss is a stop loss that moves with price, but in the profitable direction only. To create a trailing stop, either adjust the stop price with each new bar, or use the built-in trailing stop parameters in the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function. Refer to the FAQ on implementing a [trailing stop loss](https://www.tradingview.com/pine-script-docs/faq/strategies/#how-do-i-place-a-trailing-stop-loss) for information and examples.

**Scaled exits**

Scaled exits use multiple exit orders at varied price levels. When using tiered exit strategies, which progressively scale out of a position, ensure that the total quantity of all exit orders does not surpass the size of the initial entry position. Consult the FAQ on [multiple exits](https://www.tradingview.com/pine-script-docs/faq/strategies/#how-can-i-use-multiple-take-profit-levels-to-close-a-position) for more information.

**Moving a stop loss to breakeven**

Adjusting a stop loss to the breakeven point once a specific condition is met can help in risk management. Details can be found in the FAQ on [moving stop losses to breakeven](https://www.tradingview.com/pine-script-docs/faq/strategies/#how-do-i-move-my-stop-loss-order-to-breakeven).

**Adjusting position size based on stop loss**

Modify the position size relative to the stop loss to maintain a constant risk percentage of total equity. For more insights, see the FAQ on [position sizing](https://www.tradingview.com/pine-script-docs/faq/strategies/#how-can-i-risk-a-fixed-percentage-of-my-equity-per-trade).

### [How can I save the entry price in a strategy?](https://www.tradingview.com/#how-can-i-save-the-entry-price-in-a-strategy)

Scripts can access the entry price for a *specific trade*, or the average entry price for a *position*.

**Average entry price**

The [strategy.position\_avg\_price](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.position_avg_price) variable automatically updates to the average entry price of the current position. If the position consist of only one trade, the average price of the position is equal to the entry price of that single trade. If a strategy closes a market position that consists of multiple trades, trades are closed in the order they were opened, by default. Since the average price of the open position changes according to which positions are still open, be aware of the order in which trades are closed, and if necessary, configure it using the `close_entries_rule` parameter of the [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration function.

**Specific entry price**

The [strategy.opentrades.entry\_price()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.opentrades.entry_price) function returns the entry price for a given trade ID. To find the entry price for the most recent open trade, and remembering that the trade indexes start at zero, use `float entryPrice = strategy.opentrades.entry_price(strategy.opentrades - 1)`.

### [How do I filter trades by a date or time range?](https://www.tradingview.com/#how-do-i-filter-trades-by-a-date-or-time-range)

Using a date and time range filter in a strategy allows trades to be simulated only during a certain time period. Such filters can be useful to backtest specific historical periods, or to focus on particular times of the trading day.

Additionally, if the strategy sends signals for live trading, consider excluding all trades earlier than the trading start date and time, to ensure that the broker emulator starts in a neutral state.

The following example script restricts trading if a bar falls within a defined `startTime` and `endTime`, or outside of an optional intraday session window. The script colors the background red for bars that fall outside the time windows. On the screenshot, we’ve limited the trading range from June 1st 2024 to June 10th 2024, and additionally forbidden trading from 0000-0300 UTC:

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Strategy-basics-How-do-i-implement-date-time-range-filtering-in-strategies-1.D00x6Oy9_Z1drnkX.webp)

Note that:

-   We use the [time()](https://www.tradingview.com/pine-script-reference/v6/#fun_time) function to calculate whether bars are outside the user-defined session times. For additional details on integrating session data in Pine Script, refer to the [Sessions](https://www.tradingview.com/pine-script-docs/concepts/sessions/) section in the User Manual.
-   We set the `confirm` argument to `true` for the inputs that define the time range. When the script is first added to the chart, it prompts the user to confirm the values by clicking on the chart.
-   We use a constant string `TZ` in our script to represent the time zone (set to `"GMT+0"` by default). Adjust this string to the local time zone or the exchange’s time zone. We use a constant rather than an input so that we can include the time zone in input titles.

## [Order execution and management](https://www.tradingview.com/#order-execution-and-management)

### [Why are my orders executed on the bar following my triggers?](https://www.tradingview.com/#why-are-my-orders-executed-on-the-bar-following-my-triggers)

Each historical bar in a chart is composed of a single set of [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) and [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) (OHLC) data. Pine scripts execute on this data once per historical bar, at the **close** of the bar.

So that results are consistent between historical and realtime bars, strategies also execute at the close of realtime bars. The next possible moment for an order to be filled is the beginning of the next bar.

Users can [alter a strategy’s calculation behavior](https://www.tradingview.com/pine-script-docs/concepts/strategies/#altering-calculation-behavior) by configuring strategies to process orders at the close of the signal bar instead, by selecting the “Fill orders/On bar close” setting in the “Settings/Properties” tab. Programmers can do the same by setting the [process\_orders\_on\_close](https://www.tradingview.com/pine-script-docs/concepts/strategies/#process_orders_on_close) parameter to `true` in the [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration statement:

An alternative method is to specify the `immediately` parameter as `true` in a [strategy.close()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.close) or [strategy.close\_all](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.close_all) function call. This setting causes the broker emulator to close a position on the same tick that the strategy creates the close order — meaning, when bar closes instead of the beginning of the next one. The [process\_orders\_on\_close](https://www.tradingview.com/pine-script-docs/concepts/strategies/#process_orders_on_close) parameter affects all closing orders in the strategy, whereas the `immediately` parameter affects only the close order in which it is used.

However, processing orders on close might not give accurate results. For instance, if an alert occurs at the close of the session’s last bar, the actual order can be executed only on the next trading day, since the bar is already closed. In contrast, the emulator would simulate the order being filled at the previous day’s close. This discrepancy can lead to repainting, where the behavior of the strategy’s simulation on historical bars differs from that seen in live trading.

### [How can I use multiple take-profit levels to close a position?](https://www.tradingview.com/#how-can-i-use-multiple-take-profit-levels-to-close-a-position)

Setting up a strategy with multiple take profit levels enables traders to scale out of trades in segments to secure profits incrementally.

There are two main methods for scaling out at varying levels:

-   Multiple [strategy.exit](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) calls. This method is most suitable when each take-profit level has a corresponding stop loss.
-   An [OCA reduce group](https://www.tradingview.com/pine-script-docs/concepts/strategies/#strategyocareduce). This method is ideal for a different number of take-profit levels and stop losses.

#### [Multiple ​`strategy.exit()`​ functions](https://www.tradingview.com/#multiple-strategyexit-functions)

Each [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) call can set a bracket order for a specific take-profit and stop-loss level. However, if a strategy uses multiple [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) functions with the **same** stop level, each function call triggers a *separate* order (and therefore multiple order alerts). If order alerts are configured to trigger real trades, ensure that the trade system handles multiple alerts at the same stop level appropriately.

The following example script uses two separate [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) functions, each with its own stop-loss and take-profit levels. The quantity for the first bracket order is set to 50% of the total position size. This combination of orders creates a scaled exit with distinct stop levels.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Order-execution-and-management-How-can-i-set-up-multiple-take-profit-levels-to-gradually-close-out-a-position-1.B0Hj7Z0J_Z25ph33.webp)

Note that:

-   We use persistent global variables for the take-profit and stop-loss levels so that we can plot them. Otherwise, declaring the variables in the first [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) block would be simpler.

#### [Using ​`strategy.oca.reduce`​](https://www.tradingview.com/#using-strategyocareduce)

Creating exit orders as a group, using the [strategy.oca.reduce](https://www.tradingview.com/pine-script-docs/concepts/strategies/#strategyocareduce) type, ensures that when one exit order from the group is filled, the quantity of the remaining orders is reduced accordingly. This method is ideal in scripts that have an unequal number of take-profit levels to stops.

When using a group of orders whose OCA type is [strategy.oca.reduce](https://www.tradingview.com/pine-script-docs/concepts/strategies/#strategyocareduce), we recommend ensuring that the total size of all exit orders, after any reductions, matches the size of the initial entry orders. Matching the sizes guarantees that the strategy closes the position entirely without leaving any part open or inadvertently opening a new position in the opposite direction.

The following example script uses two take-profit levels but only one stop level. All three sell orders have the same `oca_name`, which means they form a group. They have `oca_type = strategy.oca.reduce` set, so that filling one of the limit orders reduces the quantity of the remaining orders. The total quantity of the exit orders matches the entry order quantity, preventing the strategy from trading an excessive number of units and causing a reversal.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Order-execution-and-management-How-can-i-set-up-multiple-take-profit-levels-to-gradually-close-out-a-position-2.aS_yB9mZ_1TxPpG.webp)

### [How can I execute a trade partway through a bar?](https://www.tradingview.com/#how-can-i-execute-a-trade-partway-through-a-bar)

On [historical bars](https://www.tradingview.com/pine-script-docs/language/execution-model/#executions-on-historical-bars), Pine scripts can access only a single set of [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) and [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) (OHLC) data per bar. Consequently, strategies are calculated once, at the close of each bar. This limitation means it’s not possible to evaluate logical conditions that occur mid-bar, such as a price cross, on historical data.

#### [Using ​`calc_on_every_tick`​](https://www.tradingview.com/#using-calc_on_every_tick)

Strategies running on [realtime bars](https://www.tradingview.com/pine-script-docs/language/execution-model/#executions-on-realtime-bars) can simulate orders partway through a bar by enabling the [calc\_on\_every\_tick](https://www.tradingview.com/pine-script-docs/concepts/strategies/#calc_on_every_tick) parameter. This setting allows the strategy to process each tick (incoming price update) and execute trades on the tick after a logical condition occurs.

#### [Using predefined prices](https://www.tradingview.com/#using-predefined-prices)

Stop or limit orders at predefined prices *can* execute orders partway through a bar, even when the strategy does not enable the `calc_on_every_tick` parameter. This method is effective on both realtime *and* historical data. Even though orders are processed on the close of historical bars, the broker emulator simulates an order fill at the predefined price level, if the broker determines that price has hit that level during the bar. For information about the assumptions that the broker emulator makes about price movements, see the [Broker emulator](https://www.tradingview.com/pine-script-docs/concepts/strategies/#broker-emulator) section of the User Manual.

The following example script uses stop and limit orders to exit a trade partway through a bar. The script calls the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function with the `stop` and `limit` parameters, determining the specific price levels at which the trade will exit.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Order-execution-and-management-How-can-i-execute-a-trade-midway-through-a-bar-before-it-fully-closes-1.D1Kusv4G_7Dxa1.webp)

### [How can I exit a trade in the same bar as it opens?](https://www.tradingview.com/#how-can-i-exit-a-trade-in-the-same-bar-as-it-opens)

Sometimes, strategy testers want to be able to exit a trade in the same bar as the entry. By default, if an exit condition occurs during the same bar that a trade is opened, the broker emulator closes the trade at the open of the *next* bar. To learn why this happens, refer to [this FAQ entry](https://www.tradingview.com/pine-script-docs/faq/strategies/#why-are-my-orders-executed-on-the-bar-following-my-triggers).

To override this default behavior, either specify exit prices, or exit with a market order at the bar close.

#### [Specifying exit prices](https://www.tradingview.com/#specifying-exit-prices)

If the entry command also sets stop-loss or take-profit orders to trigger an exit when certain price levels are reached, then the trade can exit during the same bar that it opens.

In the following example script, the trade exits within the same bar *if* the price hits either of the defined profit or loss levels. Setting small profit and loss values increases the likelihood of triggering an exit within the entry bar, although the trade could hit those levels for the first time in a subsequent bar instead.

#### [Using a market order at bar close](https://www.tradingview.com/#using-a-market-order-at-bar-close)

Another method to exit a trade in the same bar that it opens is to use a market order at the bar’s close, by setting the `immediately` argument to `true` in the [strategy.close()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.close) function.

In the following example script, if the buy order is opened, the strategy closes the position at the end of the entry bar. Scripts can call the [strategy.close()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.close) function conditionally within a local block if necessary. For simplicity, in this example we apply the command to every entry.

## [Advanced order types and conditions](https://www.tradingview.com/#advanced-order-types-and-conditions)

### [How can I set stop-loss and take-profit levels as a percentage from my entry point?](https://www.tradingview.com/#how-can-i-set-stop-loss-and-take-profit-levels-as-a-percentage-from-my-entry-point)

To set exit orders as a percentage from the entry price, the script needs the average entry price calculated by the broker emulator (which is affected by conditions including multiple entries and slippage). However, the built-in variable [strategy.position\_avg\_price](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.position_avg_price) returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) until the close of the entry bar. This means that take-profit and stop-loss orders based on the entry price can only be placed during the *next* bar.

If programmers want strategies to be able to close trades on the same bar that they are opened, there are two workarounds, each of which have their own benefits and limitations: altering the emulator behavior and using a different, fixed value.

#### [Using ​`calc_on_order_fills`​](https://www.tradingview.com/#using-calc_on_order_fills)

Setting the [calc\_on\_order\_fills](https://www.tradingview.com/pine-script-docs/concepts/strategies/#calc_on_order_fills) argument of the [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration function to `true` recalculates the strategy immediately after simulating an order fill. This setting provides access to data such as the current average price of a position on an unconfirmed bar.

The following example script sets take-profit and stop-loss orders during the entry bar, based on the entry price [strategy.position\_avg\_price](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.position_avg_price). The script uses the `calc_on_order_fills` setting to enable this behavior.

Note that:

-   If we change `calc_on_order_fills` to `false` in this script, the exit orders are placed on the bar *after* the entry bar, and can fill at very different levels depending on the movement of price.

#### [Using predefined prices](https://www.tradingview.com/#using-predefined-prices-1)

The following example script calculates the stop and limit orders based on the *closing price* of the signal bar. The disadvantage of this approach is that the close price might not match the average opening price exactly. The advantage is that this method doesn’t introduce potential *lookahead bias* like using `calc_on_order_fills`.

### [How do I move my stop-loss order to breakeven?](https://www.tradingview.com/#how-do-i-move-my-stop-loss-order-to-breakeven)

Moving a stop-loss order to breakeven can be a useful technique to manage risk.

The following example script sets a persistent `stopLoss` variable when the strategy enters a position. The script then updates the stop price to the entry price when the market price gets halfway to the take-profit level. The script calls the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function on every bar to ensure that the broker emulator receives any updates made to the `stopLoss` value. Lastly, it plots the average price according to the [strategy.position\_avg\_price](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.position_avg_price) variable for reference.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Advanced-order-types-and-conditions-How-do-i-move-my-stop-loss-to-breakeven-1.IzyaMOFu_1VWlEM.webp)

Note that:

-   This strategy uses [strategy.position\_avg\_price](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.position_avg_price) as the breakeven level. However, the real breakeven price of a trade is affected by slippage and commission.

### [How do I place a trailing stop loss?](https://www.tradingview.com/#how-do-i-place-a-trailing-stop-loss)

A trailing stop loss limits a trader’s losses while allowing a position to remain open as long as the price moves favorably.

Strategies can create trailing stops either by using the built-in functionality of the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function or by creating custom trailing stop-loss logic.

Trailing stops set in the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) use live price updates in realtime but [assumed price movements](https://www.tradingview.com/pine-script-docs/concepts/strategies/#broker-emulator) for historical bars. These assumptions can cause [repainting](https://www.tradingview.com/pine-script-docs/concepts/repainting/). This type of trailing stop is therefore potentially more responsive but less accurate.

Custom trailing stop values are typically updated at the close of each bar, and so do not capture realtime intrabar price movements with the same responsiveness. This delay helps to avoid repainting strategy results.

#### [Using built-in trailing stop functionality](https://www.tradingview.com/#using-built-in-trailing-stop-functionality)

To set a trailing stop in the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function, specify both *when* the trail should activate and *how far* behind price it should trail.

**Activation level**

When price crosses this level, the trailing stop activates. The activation level can be set as a number of ticks past the entry price via the `trail_points` parameter, or as a price value via the `trail_price` parameter.

**Trail offset**

After it activates, the stop loss trails behind the bar’s [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) or [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) price by this distance, defined in ticks using the `trail_offset` parameter.

In the following long-only example script, the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function uses the `trail_points` and `trail_offset` parameters to set a trailing stop. The stop-loss trails the [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), minus the offset points, after it activates. The script creates and plots a separate `trailingStop` variable to visualize the trailing stop price that the function calculates internally, although this is not necessary for the trailing stop to function. We also set a separate stop-loss order to close trades that go too low before they trigger the trailing stop.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Advanced-order-types-and-conditions-How-do-i-implement-a-trailing-stop-loss-1.CmsIKens_Zkm5Ho.webp)

#### [Coding a custom trailing stop](https://www.tradingview.com/#coding-a-custom-trailing-stop)

A custom trailing stop can use different activation conditions, and can trail in a different way, to the trailing stop built into the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function. To work correctly, a custom trailing stop must calculate the stop price on each bar that the stop is active, and call the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function on each bar to set the `stop` price.

The following example script triggers long and short trades based on crosses of two moving averages. A custom function calculates the trailing stop using the highest or lowest price from the last five bars, adjusted by an [Average True Range (ATR)](https://www.tradingview.com/support/solutions/43000501823-average-true-range-atr/) buffer. This method of distancing the stop by a measure of average price movement attempts to reduce premature stop triggers in volatile conditions.

Note that:

-   Because strategies run once per bar, the trailing stop price in this example script updates at the close of each bar. During realtime bars the *previous* bar’s stop value is used. This approach, while slightly delayed compared to using the built-in trailing stop described in the FAQ entry about how to place a trailing stop loss [using built-in trailing stop functionality](https://www.tradingview.com/pine-script-docs/faq/strategies/#using-built-in-trailing-stop-functionality), ensures that the trailing stop price is not subject to assumptions about intrabar price movements, and thus avoids repainting.

### [How can I set a time-based condition to close out a position?](https://www.tradingview.com/#how-can-i-set-a-time-based-condition-to-close-out-a-position)

To close positions after a certain amount of time has passed, track the entry time for each trade and close the position using [strategy.close()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.close) after the timeout.

Because strategies calculate at the close of each bar on historical data, time-based conditions can only be evaluated at the close, so **trade times are assessed in multiples of the chart bar’s duration**. Further, if the timeout value is not divisible by the duration of a chart bar, each trade will last at least one additional chart bar. For instance, setting a timeout of 100 seconds on a 1-minute chart effectively means a minimum of two bars before a position can be closed.

In realtime, the same logic applies unless the strategy uses the [calc\_on\_every\_tick](https://www.tradingview.com/pine-script-docs/concepts/strategies/#calc_on_every_tick) parameter, in which case the trade closes as soon as the first tick exceeds the timeout value. Remember that [altering emulator behavior](https://www.tradingview.com/pine-script-docs/concepts/strategies/#altering-calculation-behavior) typically introduces [repainting](https://www.tradingview.com/pine-script-docs/concepts/repainting/).

The following example script calculates the duration of each open trade by comparing the current time against the trade entry time. If a trade’s duration exceeds the specified timeout, the script closes the trade and marks the event with a comment on the chart including the trade’s duration in seconds.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Advanced-order-types-and-conditions-How-can-i-set-a-time-based-condition-to-close-out-a-position-1.n6VCruKe_1KxO3E.webp)

Note that:

-   The script uses either the time of the bar’s close using the [time\_close](https://www.tradingview.com/pine-script-reference/v6/#var_time_close) variable, or the current time from the [timenow](https://www.tradingview.com/pine-script-reference/v6/#var_timenow) variable (if the strategy uses the [calc\_on\_every\_tick](https://www.tradingview.com/pine-script-docs/concepts/strategies/#calc_on_every_tick) parameter).
-   The script uses the [built-in](https://www.tradingview.com/pine-script-docs/language/built-ins) functions [strategy.opentrades.entry\_time()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.opentrades.entry_time) and [strategy.opentrades.entry\_id()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.opentrades.entry_id) to measure trade duration and identify individual trades.
-   The [strategy.close()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.close) function uses the `immediately` argument to simulate trades at the end of the bar that exceeds the timer, rather than waiting for the opening of the next bar. Consequently, when a 120-second timeout is applied and the script runs on a 1-minute chart, it gives the appearance that trades last exactly two bars.

### [How can I configure a bracket order with a specific risk-to-reward (R:R ) ratio?](https://www.tradingview.com/#how-can-i-configure-a-bracket-order-with-a-specific-risk-to-reward-rr-ratio)

To create a bracket order, define a stop-loss and a take-profit order using a single [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) call. To apply a specific risk-to-reward ratio, calculate the distance between the entry point and the stop-loss level. This stop distance represents the “risk”. Then place the take-profit order a certain multiple of the stop distance away. The distance to the take-profit order represents the “reward”, and the ratio between them is the risk:reward (R:R ) ratio.

The following example script simulates long and short trades using inputs to define the stop distance in ticks and the R:R ratio. The `loss` parameter of the [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) function is simply the stop distance. The `profit` parameter is the stop distance multiplied by the R:R ratio. The script fills the areas between the entry and stop-loss points, and between the entry and take-profit points, to illustrate the risk and reward.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Advanced-order-types-and-conditions-How-can-i-configure-a-bracket-order-with-a-specific-risk-to-reward-rr-ratio-1.Dy3U4-6N_Z1Gtg5z.webp)

### [How can I risk a fixed percentage of my equity per trade?](https://www.tradingview.com/#how-can-i-risk-a-fixed-percentage-of-my-equity-per-trade)

Adjusting the position size to risk a fixed percentage of equity normalizes risk exposure, regardless of equity fluctuations, and helps avoid disproportionate risks across a strategy’s trading history.

Calculate the position size so that as the stop distance increases, the position size decreases, and vice-versa, to maintain a constant risk percentage:

1.  Calculate monetary *risk per contract* by multiplying the stop distance in ticks by the monetary value of each tick ([syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick)) and by the number of units each contract represents ([syminfo.pointvalue](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.pointvalue)).
    
2.  Determine *risk amount* by multiplying the current equity ([strategy.equity](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.equity)) by the percentage of equity that you want to risk.
    
3.  Calculate position size by dividing the *risk amount* by the *risk per contract*.
    

The following example script uses moving average crosses to generate long and short orders. The stop distance, risk:reward ratio, and percentage of equity to risk are all configurable via inputs. The script plots the current equity, the current value of a new position, and the percentage change in equity to the Data Window. Note that the actual exposure level can be less than intended if the available capital does not divide neatly by the unit value, particularly with small equity amounts, high unit prices, or assets such as stocks where trading partial shares is not possible.

Additionally, we display lines on the chart for the current total equity (in green) and the value of a position needed for the specified risk exposure at the current price (in blue). If the position value exceeds the total equity, the strategy requires leverage to achieve the required exposure, and the script colors the background red and displays the minimum leverage ratio needed in the data window.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Advanced-order-types-and-conditions-How-can-i-adjust-my-position-size-to-ensure-that-i-risk-a-fixed-percentage-of-my-equity-1.yi_EPCoj_Z101Tu2.webp)

Note that:

-   The stop distance in our example script is set to a constant value for demonstration purposes. In practice, the stop distance normally varies for each trade.

## [Strategy optimization and testing](https://www.tradingview.com/#strategy-optimization-and-testing)

### [Why did my trade results change dramatically overnight?](https://www.tradingview.com/#why-did-my-trade-results-change-dramatically-overnight)

Strategy results can vary over time depending on where the historical data starts. The starting point of the data set aligns with the start of the nearest day, week, month or year, depending on the chart timeframe. Additionally, different TradingView plans provide access to varying amounts of historical bars. Refer to the User Manual entry on [starting points](https://www.tradingview.com/pine-script-docs/concepts/repainting/#starting-points) for a discussion of these factors.

For strategies, this means the historical results seen today might change as the dataset’s starting point moves. This can lead to a natural [repainting](https://www.tradingview.com/pine-script-docs/concepts/repainting/) of strategy results over time. To reduce the effect of these changes on backtesting, follow these tips:

**Export strategy results**

Regularly [exporting strategy results](https://www.tradingview.com/support/solutions/43000613680-how-can-i-export-strategy-data/) to file maintains a record of performance over time despite changes in historical data. Use the “Export Data” option in the top of the [Strategy Tester](https://www.tradingview.com/pine-script-docs/concepts/strategies/#strategy-tester) to export data.

**Use Deep Backtesting**

Users with [Premium and higher plans](https://www.tradingview.com/pricing/) have access to the [Deep Backtesting](https://www.tradingview.com/support/folders/43000584695/) feature, which provides results from the entire available dataset of a symbol. Deep Backtesting results are displayed in the Strategy Tester but are not visible on the chart.

**Use Bar Replay**

Use the Bar Replay feature on the first chart bar to extend the dataset backward, allowing a strategy to run on an additional full dataset prior to the current range. This process can be repeated a few times to analyze multiple datasets.

### [Why is backtesting on Heikin Ashi and other non-standard charts not recommended?](https://www.tradingview.com/#why-is-backtesting-on-heikin-ashi-and-other-non-standard-charts-not-recommended)

Non-standard charts like [Heikin Ashi](https://www.tradingview.com/support/solutions/43000619436-heikin-ashi/), [Renko](https://www.tradingview.com/support/solutions/43000502284-renko-charts/), [Line Break](https://www.tradingview.com/support/solutions/43000502273-line-break-charts/), [Kagi](https://www.tradingview.com/support/solutions/43000502272-kagi-charts/), [Point & Figure](https://www.tradingview.com/support/solutions/43000502276-point-and-figure-pnf-charts/), and [Range Charts](https://www.tradingview.com/support/solutions/43000474007-what-s-range-interval-and-how-do-i-select-it/) offer unique perspectives on price action. However, these chart types are not suited for [strategy backtesting](https://www.tradingview.com/pine-script-docs/concepts/strategies/#notes-on-testing-strategies) or automated trading systems execution, because the prices and time intervals do not match market prices and times.

[Renko](https://www.tradingview.com/support/solutions/43000502284-renko-charts/), [Line Break](https://www.tradingview.com/support/solutions/43000502273-line-break-charts/), [Kagi](https://www.tradingview.com/support/solutions/43000502272-kagi-charts/), [Point & Figure](https://www.tradingview.com/support/solutions/43000502276-point-and-figure-pnf-charts/), and [Range Charts](https://www.tradingview.com/support/solutions/43000474007-what-s-range-interval-and-how-do-i-select-it/) simplify price action, losing some price detail. [Heikin Ashi](https://www.tradingview.com/support/solutions/43000619436-heikin-ashi/) charts calculate synthetic prices for each bar’s [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), and [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) (OHLC) values based on averages.

Further, all non-standard chart types with the exception of [Heikin Ashi](https://www.tradingview.com/support/solutions/43000619436-heikin-ashi/) charts form new price units based on price movement only and omit the element of time.

Both the distortion of price data and the omission of time in non-standard charts lead to unrealistic and potentially misleading backtesting results.

Programmers can specify the `fill_orders_on_standard_ohlc` parameter of the [strategy](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration, which causes the strategy to calculate on standard chart data even if the current view is of Heikin Ashi candles. The user can do the same thing by by enabling the “Fill orders on standard OHLC” option in the strategy’s [properties](https://www.tradingview.com/support/solutions/43000628599). This option has no effect on other non-standard chart types, because they use non-standard time as well as price.

For a more detailed analysis of how non-standard chart types affect strategy results, refer to [this script](https://www.tradingview.com/script/q9laJNG9-Backtesting-on-Non-Standard-Charts-Caution-PineCoders-FAQ/) from the [PineCoders](https://www.tradingview.com/u/PineCoders/) account.

### [How can I backtest deeper into history?](https://www.tradingview.com/#how-can-i-backtest-deeper-into-history)

Different TradingView [plans](https://www.tradingview.com/pricing/) give access to different amounts of historical information. To conduct more comprehensive backtesting in Pine Script, exploring further into an asset’s historical data, use Bar Replay or Deep Backtesting.

**Bar Replay**

Starting the [Bar Replay](https://www.tradingview.com/support/solutions/43000712747-what-is-bar-replay/) from the first chart bar in history effectively rolls back the dataset to an earlier point in time. Each iteration of the bar replay extends the dataset further back, offering analysis of multiple historical datasets. However, there is a limit to the number of times this process can be repeated. This method has the added benefit of visualizing the strategy’s performance directly on the chart, which can be insightful for understanding trade entries, exits, and behavior during specific historical market conditions.

**Deep Backtesting**

For TradingView users with [Premium and higher plans](https://www.tradingview.com/pricing/), the [Deep Backtesting](https://www.tradingview.com/support/folders/43000584695/) feature calculates the strategy on *all* historical data available for the selected symbol. The results are displayed in the Strategy Tester but are not visible on the chart. The results from Deep Backtesting might be different from results from the [Strategy Tester](https://www.tradingview.com/pine-script-docs/concepts/strategies/#strategy-tester) in regular mode, as explained in [this Help Center article](https://www.tradingview.com/support/solutions/43000666266/).

### [How can I backtest multiple symbols?](https://www.tradingview.com/#how-can-i-backtest-multiple-symbols)

Each Pine Script strategy runs on one symbol at a time. To evaluate a strategy across various markets or instruments:

-   Apply the strategy to the chart and then switch the chart to the desired symbol.
-   Use TradingView’s watchlist feature to organize and quickly access different symbols.
-   Export the results from the [Strategy Tester](https://www.tradingview.com/pine-script-docs/concepts/strategies/#strategy-tester) and use external tools such as spreadsheet software to compare the performance of a strategy on different symbols.

### [What does Bar Magnifier do?](https://www.tradingview.com/#what-does-bar-magnifier-do)

The [Bar Magnifier](https://www.tradingview.com/pine-script-docs/concepts/strategies/#bar-magnifier) feature, available for TradingView [Premium and Ultimate](https://www.tradingview.com/pricing/) account holders, significantly enhances the accuracy of order fills in strategy backtests. This tool uses data from lower timeframes to obtain more detailed price movement within a bar, which can result in more precise order fills. When selected, Bar Magnifier mode replaces the assumptions that the [broker emulator](https://www.tradingview.com/pine-script-docs/concepts/strategies/#broker-emulator) must make about price movement using only a single set of OHLC values for each historical bar.

The Bar Magnifier chooses the lower timeframe based on the chart timeframe:

Chart Timeframe

Intrabar Timeframe

1S

1S

30S

5S

1

10S

5

30S

10

1

15

2

30

5

60

10

240

30

1D

60

3D

240

1W

1D

To fully appreciate the effectiveness of Bar Magnifier, refer to the script demonstrations in the section about [Bar Magnifier](https://www.tradingview.com/pine-script-docs/concepts/strategies/#bar-magnifier) in the User Manual.

## [Advanced features and integration](https://www.tradingview.com/#advanced-features-and-integration)

### [Can my strategy script place orders with TradingView brokers?](https://www.tradingview.com/#can-my-strategy-script-place-orders-with-tradingview-brokers)

Pine Script strategies and indicators cannot directly place orders on exchanges. Traders can use external tools or platforms that can interpret alert signals from Pine scripts using [webhooks](https://www.tradingview.com/support/solutions/43000529348-about-webhooks/) and execute trades accordingly.

### [How can I add a time delay between orders?](https://www.tradingview.com/#how-can-i-add-a-time-delay-between-orders)

Adding a time delay between orders can help to prevent too many trades in a short time. Strategies can also prevent trading for a time after a series of losses. Here’s how to set up a time delay between orders:

-   Define the delay duration, whether in time units (minutes, hours, days) or a number of bars. For time-based delays, convert the chosen time unit into milliseconds, because Pine [time variables](https://www.tradingview.com/pine-script-docs/concepts/time/#time-variables) use milliseconds.
-   Check the [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) or [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index) of the last trade using [strategy.closedtrades.exit\_time()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.closedtrades.exit_time) or [strategy.closedtrades.exit\_bar\_index()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.closedtrades.exit_bar_index).
-   If the difference between the current bar `time` or `bar_index` and that of the last trade’s exit exceeds the delay duration, set a boolean flag to allow new orders. Make sure to include the flag in the strategy entry conditions.

The following example script provides two methods for delaying orders: a time-based delay or a specified number of bars. The strategy creates a long entry order when either the `time` of a bar or its `bar_index` exceeds the set delay from the last active trade bar. No other conditions are used for entry in this demonstration, but users can add their own logic to these conditions.

To keep the chart clean, the script calls the [strategy.close()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.close) function to close active trades after they have been open for 10 bars. The script uses background shading, labels and arrows to illustrate the trade entries and exits.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Advanced-features-and-integration-How-can-i-implement-a-time-delay-between-orders-1.Ln04vrEQ_Z1yPkca.webp)

Consider the following limitations when adding time-based delays.

**Historical bars**

Strategies calculate at the close of each bar, so they can only evaluate time-based conditions at that moment. This constraint entails that on historical bars, **delay times are assessed in increments equal to the chart bar’s duration**.

**Session times**

Strategies cannot evaluate delays when the market is closed, because there are no price updates to trigger script execution. This means that if a delay extends beyond the end of a trading session, the delay condition cannot be identified until the script runs again on the next session, resulting in a longer-than-anticipated time between orders.

**Delay duration on different timeframes**

If the delay value is not divisible by the duration of a chart bar, each delay lasts at least one additional chart bar. For instance, setting a delay of 100 seconds on a 1-minute chart effectively means a minimum of two bars before the delay is exceeded.

### [How can I calculate custom statistics in a strategy?](https://www.tradingview.com/#how-can-i-calculate-custom-statistics-in-a-strategy)

To track metrics other than the default metrics that the Strategy Tester tracks, strategies can calculate custom statistics. These calculations might need to detect order executions, track closed trades, monitor entries into trades, and assess whether a trade is active. Changes in [built-in](https://www.tradingview.com/pine-script-docs/language/built-ins/#built-in-variables) variables such as [strategy.opentrades](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.opentrades) and [strategy.closedtrades](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.closedtrades) can track the execution of orders.

The following example script uses a moving average crossover strategy to generate orders. It calculates custom metrics, including the price risk at entry, average position size, and the average percentage of bars involved in trades across the dataset, and plots the custom metrics and some built-in variables to the Data Window. Users can view the history of values plotted in the Data Window by moving the cursor over any bar. In contrast, the Strategy Tester summarizes data over the entire testing period.

![image](https://www.tradingview.com/pine-script-docs/_astro/Strategies-Advanced-features-and-integration-How-can-i-calculate-custom-statistics-in-a-strategy-1.BCecXRri_nz4Cu.webp)

Note that:

-   The strategy incorporates [trading costs](https://www.tradingview.com/pine-script-docs/concepts/strategies/#simulating-trading-costs). Failing to account for these costs can lead to an unrealistic perception of strategy performance and diminish the credibility of test results.
-   We round the [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) and [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) (OHLC) built-in variables to the symbol’s precision. This rounding ensures that any statistics the script calculates align within the [Strategy Tester](https://www.tradingview.com/pine-script-docs/concepts/strategies/#strategy-tester) and with strategy order-related built-in variables.
-   The script creates global variables for the changes in built-in variables for open and closed trades so that the [ta.change](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.change) function is called on every bar for consistency.

### [How do I incorporate leverage into my strategy?](https://www.tradingview.com/#how-do-i-incorporate-leverage-into-my-strategy)

Trading with *leverage* means borrowing capital from a broker to control larger position sizes than the amount of capital risked. This amplifies both potential profits and losses, making it a powerful but risky tool. The amount of the trader’s capital that they risk is called the *margin*.

For example, setting a 20% margin ratio means that the trader’s balance funds only 20% of the position’s value, allowing positions up to five times the account balance. A margin ratio of 20% is therefore the same as 5:1 leverage. With an available balance of $10,000 and a 20% margin setting, a strategy can open positions up to $50,000 in value.

Pine Script strategies can simulate trading with leverage by specifying margin requirements for long and short positions. Users can adjust the “Margin for long positions” and Margin for short positions” in the strategy’s “Properties” tab. Programmers can set the default margin in the script using the `margin_long` and `margin_short` parameters in the [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration function.

For more information on using leverage in strategies, see the Help Center article [How do I simulate trading with leverage?](https://www.tradingview.com/support/solutions/43000717375-how-do-i-simulate-trading-with-leverage/)

### [Can you hedge in a Pine Script strategy?](https://www.tradingview.com/#can-you-hedge-in-a-pine-script-strategy)

When traders offset the risk of one position by opening another position at the same time, this is called *hedging*.

The main ways to hedge an open position are:

-   By opening a second position in a related asset that is expected to move in the opposite direction to the first asset.
-   By opening a short position to offset a long position or vice-versa.
-   By using derivatives such as options.

Strategies cannot use these methods, because Pine strategies can only have positions open in one direction at a time, either long or short. Pine strategies run on only the chart asset and cannot open positions in different assets.

### [Can I connect my strategies to my paper trading account?](https://www.tradingview.com/#can-i-connect-my-strategies-to-my-paper-trading-account)

Pine Script does not support placing orders using the brokers integrated via the Trading Panel, or using TradingView’s built-in [paper trading account](https://www.tradingview.com/support/solutions/43000516466-paper-trading-main-functionality/). The Strategy Tester closely mimics a paper trading account by simulating orders and tracking theoretical positions and capital in a risk-free environment.

Strategies can customize [order fill alerts](https://www.tradingview.com/pine-script-docs/concepts/strategies/#strategy-alerts) to include detailed results and performance metrics in the alert strings, providing a record of the strategy’s theoretical fills and overall performance in realtime.

## [Troubleshooting and specific issues](https://www.tradingview.com/#troubleshooting-and-specific-issues)

### [Why are no trades executed after I add the strategy to the chart?](https://www.tradingview.com/#why-are-no-trades-executed-after-i-add-the-strategy-to-the-chart)

If a strategy that is running on the chart does not place any orders, the Strategy Tester’s “Overview” tab displays the message, “This strategy did not generate any orders throughout the testing range.” By contrast, while no strategy is loaded and visible on the chart, the Strategy Tester displays a different message: “To test a strategy, apply it to the chart.”

If a valid script that uses the [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration statement is running but is not placing any orders, consider the following potential problems and their solutions:

**Lack of order placement commands**

The strategy must use either the [strategy.order()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.order) or [strategy.entry()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.entry) order [placement commands](https://www.tradingview.com/pine-script-docs/concepts/strategies/#order-placement-and-cancellation) to place orders. Add [log.info](https://www.tradingview.com/pine-script-reference/v6/#fun_log.info) messages and review the Pine Logs to check whether the conditions to run the commands are met.

**Insufficient capital**

Verify that the strategy has enough initial capital to cover the position sizes it attempts to open. Remember, the cost of entering a futures contract position is the chart price multiplied by the [syminfo.pointvalue](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.pointvalue), which can be significantly greater than the chart price. For a quick fix, increase the initial capital to a very high value in the *Properties* tab.

**Runtime errors**

Check for runtime errors indicated by a red exclamation mark on the chart pane next to the script’s title. Resolve any issues by correcting the script as necessary.

For more detailed guidance and troubleshooting tips, refer to the dedicated article on this topic in the [Help Center](https://www.tradingview.com/support/solutions/43000478450-i-ve-successfully-added-a-strategy-to-my-chart-but-it-doesn-t-generate-orders/).

### [Why does my strategy not place any orders on recent bars?](https://www.tradingview.com/#why-does-my-strategy-not-place-any-orders-on-recent-bars)

If a strategy places one or more orders early in the testing range but then stops placing orders, check the following issues.

**Total account loss**

Check whether the simulated account balance experienced a total loss of equity earlier in the available history. As a result, the account might lack sufficient capital to continue trading the symbol and fail to show trades only in the chart’s recent history.

**No exit condition**

Some programmers define entry conditions that rely on having no positions currently open. Make sure to explicitly close trades by specifying corresponding exit conditions for all trades. Without explicit instructions to close an open position using [strategy.close()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.close) or [strategy.exit()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy.exit) commands, the strategy might display only a single entry order early in the chart’s history and in the *List of Trades* tab. If trades are not closed, they do not generate results in the *Overview*.

### [Why is my strategy repainting?](https://www.tradingview.com/#why-is-my-strategy-repainting)

Pine scripts *repaint* if they behave differently on historical and realtime bars. If strategies repaint, their backtesting results are not reliable because they do not accurately represent the strategy’s behavior in realtime.

Some strategy properties cause repainting:

-   The [calc\_on\_every\_tick](https://www.tradingview.com/pine-script-docs/concepts/strategies/#calc_on_every_tick) setting causes a strategy to recalculate with every price update, which may cause orders and alerts to trigger during the formation of a bar in realtime. By contrast, on historical bars, calculations are performed at the close of the bar.
-   The [calc\_on\_order\_fills](https://www.tradingview.com/pine-script-docs/concepts/strategies/#calc_on_order_fills) setting causes a strategy to recalculate immediately after simulating an order fill. For example, this feature is particularly useful for strategies that rely on entry prices to set exit prices on the entry bar, rather than waiting for the bar to close, such as the first example script in the FAQ entry [How can I set stop-loss and take-profit levels as a percentage from my entry point using `calc_on_order_fills`?](https://www.tradingview.com/pine-script-docs/faq/strategies/#using-calc_on_order_fills) However, using this setting can introduce *lookahead bias* into the strategy, leading to potentially unrealistic outcomes. For instance, if a strategy’s entry conditions are met within a bar that also triggers an exit, the strategy would execute an entry order within the same bar on the next tick. On historical bars, such entries could occur at any of the bar’s [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), or [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) (OHLC) prices, resulting in entry prices that are unrealistically favorable.
-   Since strategies and their alerts execute at the close of a historical bar, the next possible moment for an entry order to be filled is the beginning of the next bar. However, the [process\_orders\_on\_close](https://www.tradingview.com/pine-script-docs/concepts/strategies/#process_orders_on_close) setting causes the strategy to use the close price of the bar where the condition is met for its order prices instead. See the FAQ entry [Why are my orders executed on the bar following my triggers?](https://www.tradingview.com/pine-script-docs/faq/strategies/#why-are-my-orders-executed-on-the-bar-following-my-triggers) for more information.

To avoid repainting, set the [calc\_on\_every\_tick](https://www.tradingview.com/pine-script-docs/concepts/strategies/#calc_on_every_tick), [calc\_on\_order\_fills](https://www.tradingview.com/pine-script-docs/concepts/strategies/#calc_on_order_fills), and [process\_orders\_on\_close](https://www.tradingview.com/pine-script-docs/concepts/strategies/#process_orders_on_close) parameters to `false` in the [strategy()](https://www.tradingview.com/pine-script-reference/v6/#fun_strategy) declaration statement.

Additionally, using unfixed data from a higher timeframe can cause repainting. If the data from the higher timeframe changes during the higher timeframe bar, this can change the script’s oputput for historical bars. Ensure that strategies use only fixed values from a higher timeframe, as described in [Avoiding repainting](https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/#avoiding-repainting).

Although these are the most common causes of repainting in strategies, they are not the only causes. For additional information, refer to the section on [repainting](https://www.tradingview.com/pine-script-docs/concepts/repainting/) in the User Manual.

### [How do I turn off alerts for stop loss and take profit orders?](https://www.tradingview.com/#how-do-i-turn-off-alerts-for-stop-loss-and-take-profit-orders)

In automated trading strategies, it is common practice to set stop-loss and take-profit orders at the same time as an entry order, using the alert from the entry order as a trigger. In this case, sending alerts for the stop-loss and take-profit order fills can be unnecessary or even problematic. To disable alerts for a specific order placement command, set the `disable_alert` parameter to `true`. The broker emulator still simulates the fills for these orders, but sends no alerts for them.

Here is an example of an order fill command with this parameter set:
