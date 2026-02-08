---
source: https://www.tradingview.com/pine-script-docs/faq/times-dates-and-sessions
title: Times, dates, and sessions
exported_at: 2026-02-06T10:53:37.254Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [FAQ](https://www.tradingview.com/pine-script-docs/faq) / Times, dates, and sessions

# [Times, dates, and sessions](https://www.tradingview.com/#times-dates-and-sessions)

## [How can I get the time of the first bar in the dataset?](https://www.tradingview.com/#how-can-i-get-the-time-of-the-first-bar-in-the-dataset)

The following example script initializes a variable using the [var](https://www.tradingview.com/pine-script-docs/language/variable-declarations/#var) keyword on the first bar and then never updates it again. The variable stores the value of the [time](https://www.tradingview.com/pine-script-reference/v6/#fun_time) built-in, which represents the time of the bar open in UNIX format (milliseconds since 00:00:00 UTC on 1 January 1970).

## [How can I convert a time to a date-time string?](https://www.tradingview.com/#how-can-i-convert-a-time-to-a-date-time-string)

The built-in function [str.format\_time()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.format_time) translates a UNIX timestamp into a string representation of date and time. In the following example script, we provide four distinct methods to obtain the date-time string, two of which offset the date and time into the future. To improve readability, we use a custom function, `timeToString()`, which calls [str.format\_time()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.format_time) and applies a consistent format, instead of specifying the format for every function call.

The format `"YYYY.MM.dd @ HH:mm:ss"` is similar to the ISO 8601 date and time representation, but with periods to separate parts of the date, and an `@` symbol between the date and time. For more formatting customization options, consult the [str.format\_time()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.format_time) documentation.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-convert-a-time-to-a-date-time-string.D2uzseAs_Z2h7U0u.webp)

## [How can I find out how many days are in the current month?](https://www.tradingview.com/#how-can-i-find-out-how-many-days-are-in-the-current-month)

The following example script calculates the number of days in the current month, including adjustments for leap years. By default, the `daysPerMonth()` function uses the current year and month, but any year or month number can be passed as arguments:

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-know-how-many-days-are-in-the-current-month-1.B9TubEEu_Z1VSzdL.webp)

## [How can I detect the chart’s last day?](https://www.tradingview.com/#how-can-i-detect-the-charts-last-day)

Scripts can detect the last day on a chart in different ways. However, because the [last\_bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_last_bar_time) and [timenow](https://www.tradingview.com/pine-script-reference/v6/#var_timenow) variables constantly update to mirror the time of the newest bar, each subsequent realtime bar is *also* interpreted as if it is the chart’s last day.

### [Using ​`timeframe.change`​](https://www.tradingview.com/#using-timeframechange)

This example script checks for all of these conditions:

-   The daily timeframe begins a new day.
-   The difference between the time of the last chart bar (retrieved using [last\_bar\_time](https://www.tradingview.com/pine-script-reference/v6/#var_last_bar_time)) and the current bar’s time (from [time](https://www.tradingview.com/pine-script-reference/v6/#var_time)) is less than the time in one day.

The script colors the background red on the last day.

### [Using ​`timenow`​](https://www.tradingview.com/#using-timenow)

This script uses the [timenow](https://www.tradingview.com/pine-script-reference/v6/#var_timenow) variable to retrieve the current time — not the time of the bar on which the script is executing, but the time of the latest chart update. We pass this time as input to the built-in functions [year()](https://www.tradingview.com/pine-script-reference/v6/#fun_year), [month()](https://www.tradingview.com/pine-script-reference/v6/#fun_month), and [dayofmonth()](https://www.tradingview.com/pine-script-reference/v6/#fun_dayofmonth) to calculate the year, month, and day of the month for that time. We compare these calculated values with the built-in variables [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), and [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), which store the year, month, and day of the month of the current chart bar. When the year, day and month of the latest chart update match the values of the current bar, then the script is executing on bars from the most recent day.

## [How can I get bar’s trading date on symbols with an overnight session?](https://www.tradingview.com/#how-can-i-get-bars-trading-date-on-symbols-with-an-overnight-session)

Some symbols trade overnight, which means that today’s trading day actually started yesterday, or even several days ago. Many futures and Forex pairs trade overnight. Trading hours are defined by the exchange. On timeframes of one day and above, the chart visually adjusts the dates of these bars to ensure the date corresponds to the bar’s trading day; on intraday timeframes the date and time are shown as they are.

In Pine Script, the opening time of a bar is represented by the variable [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), which also returns the date and time without adjustment. Variables that return date-related values, like [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), etc., are calculated based on this opening time, which can lead to unexpected behavior on overnight symbols.

The example script below outputs the value of the built-in [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth) variable onto a chart as a label. The following screenshot shows the output of this script on two symbols: one stock and one Forex. We added a vertical line on the chart using the drawing tools to highlight the bar that represents May 22nd.

The stock symbol “NASDAQ:AAPL ” displays on the upper chart. Its trading hours open and close within a single day with no overnight session. Therefore, the label displays the same day as the vertical line.

In contrast, on the lower chart, which displays the “FX:EURUSD ” symbol, the label shows `21` on the bar marked May 22nd. This is because the trading for May 22 actually starts on May 21, at 17:00 in the exchange’s time zone, and the [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth) variable uses this time to determine the day of the month for this bar.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-get-bars-trading-date-on-overnight-symbols-1.BMFIXxaR_Z1zcsxU.webp)

There is a way to avoid this issue. Each date-related variable like [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth) has a corresponding function with the same name, e.g., [dayofmonth()](https://www.tradingview.com/pine-script-reference/v6/#fun_dayofmonth). The function takes two parameters, `time` and `timezone`, which together allow you to specify the exact timestamp to convert to a date.

In addition, the [time\_tradingday](https://www.tradingview.com/pine-script-reference/v6/#var_time_tradingday) variable returns the timestamp of 00:00 UTC of the *trading day* the bar belongs to, regardless of the bar’s actual opening time. You can pass this timestamp to the [dayofmonth()](https://www.tradingview.com/pine-script-reference/v6/#fun_dayofmonth) function along with the `"UTC"` time zone to extract the date from the trading day of the bar, instead of its opening time. Below, we update our example script to use this method:

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-get-bars-trading-date-on-overnight-symbols-2.CbFg8vvY_Z1k78tT.webp)

Note that:

-   Here, we add `"UTC"` as the time zone for the [dayofmonth()](https://www.tradingview.com/pine-script-reference/v6/#fun_dayofmonth) calculation, because [time\_tradingday](https://www.tradingview.com/pine-script-reference/v6/#var_time_tradingday) always returns the trading day as 00:00 in the UTC time zone. The variable returns 00:00 because its only purpose is to specify a year, month, and day, and its hour and minute components carry no specific meaning.

## [How can I plot a value starting n months or years back?](https://www.tradingview.com/#how-can-i-plot-a-value-starting-n-months-or-years-back)

The [timestamp()](https://www.tradingview.com/pine-script-reference/v6/#fun_timestamp) function can accept negative argument values and convert them to accurate dates. For instance, a negative month value deducts the corresponding number of months from the outcome.

Our example script calculates the date three months prior to the current time, using the [timestamp()](https://www.tradingview.com/pine-script-reference/v6/#fun_timestamp) function to create a timestamp that is the configured amount of time prior to the time now, as measured using [timenow](https://www.tradingview.com/pine-script-reference/v6/#var_timenow). As the script executes on each bar, it compares the bar [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) with the previously calculated timestamp. When the time of a bar matches our specified target date, we assign the high of that bar as our value to plot and color the background red for demonstration.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-plot-a-value-starting-n-months-years-back-1.DmQSNam2_HYAtB.webp)

## [How can I track highs and lows for a specific timeframe?](https://www.tradingview.com/#how-can-i-track-highs-and-lows-for-a-specific-timeframe)

The following example script tracks the high and low values of a timeframe that the user selects. Our script avoids using [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.security) calls, which are resource-intensive.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-track-highs-lows-for-a-specific-timeframe-1.CzQ5vZps_Vmwyy.webp)

**Note that:**

-   We detect the beginning of a new timeframe by passing the period input to the [timeframe.change()](https://www.tradingview.com/pine-script-reference/v6/#fun_timeframe.change) function.
-   The script resets the `hi` and `lo` variables at the beginning of a new timeframe and then trails `hi` up and `lo` down.
-   We change the color of plots to [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) every time a new timeframe begins, to visually distinguish between periods.

## [How can I track the highs and lows within a specific session or time of day?](https://www.tradingview.com/#how-can-i-track-the-highs-and-lows-within-a-specific-session-or-time-of-day)

To find if a time is within a specific session, pass a [time-based session string](https://www.tradingview.com/pine-script-docs/concepts/sessions/#time-based-sessions) to the [time()](https://www.tradingview.com/pine-script-reference/v6/#fun_time) function, which retrieves the UNIX time of the current bar based on a given timeframe and session. If the time point falls outside the session, the function returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

In the following example script, on the first bar that the time is in session, we set the `hi` and `lo` variables to the source inputs provided by the user ([high](https://www.tradingview.com/pine-script-reference/v6/#var_high) and [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) by default). During the session we trail the `hi` value up and the `lo` value down. The script also highlights the background red when a bar’s time falls outside the session time.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-track-the-highs-lows-within-a-specific-session-or-time-of-day-1.CKWpgvoE_i2qEW.webp)

**Note that:**

-   We use the 3-parameter version of the [time()](https://www.tradingview.com/pine-script-reference/v6/#fun_time) function to ascertain whether we are within user-specified hours and time zone for tracking highs and lows.
-   We pass a session input and an optional time zone to the [time()](https://www.tradingview.com/pine-script-reference/v6/#fun_time) function.

## [How can I make an entire custom session visible?](https://www.tradingview.com/#how-can-i-make-an-entire-custom-session-visible)

Scripts can use custom time-based sessions by defining a session string, as explained in the [Time-based sessions](https://www.tradingview.com/pine-script-docs/concepts/sessions/#time-based-sessions) section of the [Sessions](https://www.tradingview.com/pine-script-docs/concepts/sessions) page.

The following example script takes a user-defined session and marks it on the chart using lines and a linefill. The script highlights the session that the current bar is in, or if the current bar is outside a session, it highlights the next future session:

Note that:

-   The lowest timeframe to use, assuming that the session allows 24-hour trading 7 days a week, to search forward one whole day, is 5 minutes. Therefore, if the chart timeframe is lower than “5m”, the script throws a runtime error.
-   The script uses [time()](https://www.tradingview.com/pine-script-reference/v6/#fun_time-1) and [time\_close()](https://www.tradingview.com/pine-script-reference/v6/#fun_time_close) functions in loops, with positive and negative values for the `bars_back` parameter to search forwards and backwards in time.

## [How can I track highs and lows for periods within a bar?](https://www.tradingview.com/#how-can-i-track-highs-and-lows-for-periods-within-a-bar)

Historical bars contain one set of OHLC data for each bar. To identify values and times that start or end *within* a chart bar, intrabar inspection is necessary, using data from lower timeframes.

For instance, on an hourly chart, the market open might occur mid-bar, making it hard to determine pre-market highs and lows. Pulling data from a lower timeframe, such as a 15-minute chart, provides a clearer view of that hour’s events.

The following example script calculates pre-market highs and lows from 15-minute chart data.

-   First, we define a function called `hiLoBetweenTime()` to track the highs and lows within a session.
-   Next, we modify the symbol’s ticker using [ticker.modify()](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.modify) to include extended session data, ensuring that the script identifies premarket highs and lows even when the chart uses regular trading hours.
-   Finally, we pass the `hiLoBetweenTime()` function as the `expression` of the [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.security) function, with the modified ticker as the `symbol`. The [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.security) function evaluates the `hiLoBetweenTime()` function *within the context of the lower timeframe* to calculate the session’s highs and lows.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-track-highs-lows-between-specific-intrabar-hours-1.BEXeNwQA_2fjLL2.webp)

**Note that:**

-   The script raises an error using [runtime.error()](https://www.tradingview.com/pine-script-reference/v6/#fun_runtime.error) if the chosen lower timeframe for intrabar inspection is not shorter than the main chart’s timeframe. Including error-checking such as this when working with timeframes makes the script more robust.

## [How can I detect a specific date and time?](https://www.tradingview.com/#how-can-i-detect-a-specific-date-and-time)

The simplest way to detect a specific date and time is to check the [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) variable, which returns the timestamp of the current bar’s open. If this matches a certain timestamp, then the script has detected that specific date and time.

The following example script colors the background green when the chart time exactly matches a date and time that the user inputs.

However, matching an exact date and time is not very useful. If the target time does not coincide with the opening of a candle on the chart timeframe, then that exact time never matches. For example, if the user specifies “2025-03-24 10:01” as the target time for the script above, then it never matches on any timeframe above one minute.

The following script behaves more intuitively, by coloring the background if a target time input by the user falls anywhere within a particular chart bar. The script colors one and only one bar even if the time does not match the open of a bar. The days, hours, and minutes are all tested separately to see if they match the target time, and these boolean conditions must all be true in order for the background to be colored. If the chart timeframe is too high, we set the corresponding lower time conditions to true so that they do not prevent the overall condition from firing. For example, if the timeframe is one day or above, we bypass the `isTargetHour` condition by setting it to true without evaluating the number of hours.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-detect-a-specific-date-time-1.BRXAWfjw_Z26ERf4.webp)

**Note that:**

-   The script does not work on timeframes less than one minute, because the time input does not use seconds. The script could be extended to work on timeframes of one month and higher.
-   We use `confirm = true` for the time input, which prompts the script user to select a date and time when the script first loads on the chart. The time selected in this way is always equal to the time of the selected bar’s open, but the user can change it in the “Settings” window.
-   We use the built-in variables [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), and [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), which store the time of the current bar’s open.
-   We use the built-in functions [year()](https://www.tradingview.com/pine-script-reference/v6/#fun_year), [month()](https://www.tradingview.com/pine-script-reference/v6/#fun_month), [dayofmonth()](https://www.tradingview.com/pine-script-reference/v6/#fun_dayofmonth), [hour()](https://www.tradingview.com/pine-script-reference/v6/#fun_hour), and [minute()](https://www.tradingview.com/pine-script-reference/v6/#fun_minute) to retrieve the time of the current bar’s close, and to evaluate the time that is input by the user.

## [How can I know the date when the highest value was found?](https://www.tradingview.com/#how-can-i-know-the-date-when-the-highest-value-was-found)

To determine the date on which the highest value occurred, the following example script uses the [ta.highest()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.highest) function to find the highest value within a certain lookback period, and the [ta.highestbars()](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.highestbars) function to find how many bars back this value occurred. If the highest point occurs on the current bar, the number of bars back, or *offset*, is zero. In our example script, when this condition is met, we update labels showing the time at the respective highest or lowest price.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-know-the-date-when-the-highest-value-was-found-1.ScXUxlvD_Z13zsCr.webp)

**Note that:**

-   We declare the high and low labels with [var](https://www.tradingview.com/pine-script-docs/language/variable-declarations/#var) but supply [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values for the x and y coordinates, so that the labels do not appear until these parameters are defined.
-   When the bar offset functions return zero, we modify the respective label to display the bar time.
-   The script plots the highest and lowest level for visual reference.

## [How can I detect bars opening at a specific hour?](https://www.tradingview.com/#how-can-i-detect-bars-opening-at-a-specific-hour)

The following example script demonstrates three methods for detecting bars that open at 18:00 hours:

**Check the current bar’s time**

We check whether the built-in [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour) variable is equal to eighteen and the minute variable is equal to zero.

**Detect the start of the session**

Using the [time()](https://www.tradingview.com/pine-script-reference/v6/#fun_time) function with a [time-based session string](https://www.tradingview.com/pine-script-docs/concepts/sessions/#time-based-sessions) returns the time of the current bar if it is within the session time. If it’s outside the session time, the function returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). We determine the first bar that falls within the session by verifying that the current returned time is not [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) but was [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) one bar earlier.

**Check current time against a timestamp**

We generate a timestamp using the [timestamp()](https://www.tradingview.com/pine-script-reference/v6/#fun_timestamp) function by specifying 18 hours and 0 minutes, as well as the current day, month, and year. We then verify whether the bar’s time matches this timestamp.

**Note that:**

-   To ensure that the numbers do not plot on top of one another, we use the technique described in the FAQ entry [How can I stack plotshape text?](https://www.tradingview.com/pine-script-docs/faq/strings-and-formatting/#how-can-i-stack-plotshape-text)

## [Can I time the duration of a condition?](https://www.tradingview.com/#can-i-time-the-duration-of-a-condition)

Normally, variables reset every time the script performs a new iteration. This process is called *rollback* and is described in the [Execution model](https://www.tradingview.com/pine-script-docs/language/execution-model/#executions-on-realtime-bars) page of the User Manual.

By contrast, variables declared with [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) *preserve* their values between realtime updates. This behavior allows scripts to track conditions during bars.

The following example script uses the `secondsSince()` function from the PineCoders’ [time](https://www.tradingview.com/script/tyeeNU9I-Time/) library. This function uses variables declared with [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) to track the number of seconds that elapse within a realtime bar while a condition remains true. Our script waits for price to move a user-defined number of ticks from the [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), and then starts a timer. When the appropriate number of seconds elapses, it triggers an alert. A table displays these conditions in real time.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-Can-i-time-the-duration-of-a-condition-1.BgWHsjTH_TIPMh.webp)

**Note that:**

-   The `secondsSince()` function from the PineCoders’ [time](https://www.tradingview.com/script/tyeeNU9I-Time/) library resets the timer if the supplied condition (in this case, the price condition) becomes false at any time.
-   The `secondsSince()` function only works in real time, because it relies on intrabar updates, which are not present on historical bars. Therefore, it is possible for the timer to exceed a given specified time, especially on symbols with low liquidity, if a bar update does not occur around the time that the timer should finish.
-   We include the option to reset the timer on every bar or not, for demonstration purposes. The price condition in this example script resets on each bar, but other implementations might use different conditions.

For more information on the `secondsSince()` function and the use of [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) variables, consult the PineCoders’ [Using `varip` variables](https://www.tradingview.com/script/ppQxBISk-Using-varip-variables-PineCoders/) publication.

## [How can I identify the nth occurrence of a weekday in the month?](https://www.tradingview.com/#how-can-i-identify-the-nth-occurrence-of-a-weekday-in-the-month)

The following example script colors the background of the nth occurence of a user-configurable weekday. This identification can be useful for scheduled events that occur on specific weekdays, such as certain options expiry days.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-identify-the-nth-occurance-of-a-weekday-in-the-month-1.-p0cMTpr_1vjPjM.webp)

**Note that:**

-   We use an [enum input](https://www.tradingview.com/pine-script-docs/concepts/inputs/#enum-input) to specify the target weekday, and convert it to an integer using a [switch structure](https://www.tradingview.com/pine-script-docs/language/conditional-structures/#switch-structure).
-   The custom function `daysPerMonth()` calculates the number of days in any given month, considering leap years.
-   The `weekdayOfMonth()` function determines the timestamp for the nth occurrence of a selected weekday within a specific month. This function first calculates the start time of the month and assesses the total number of days it contains. The function accounts for the unique characteristic of futures symbols, which begin trading on Sunday night, potentially causing a one-day discrepancy in the calculation.
-   We plot the time of the bar close and of the occurence to the Data Window.

## [How can I count down the remaining time in a bar?](https://www.tradingview.com/#how-can-i-count-down-the-remaining-time-in-a-bar)

Users can display a countdown on the price scale of the chart that shows the time remaining in each bar, by enabling the “Countdown to bar close” option in the “Scales and lines” section of the chart “Settings” menu. Our example script below displays a similar countdown timer. This script functions on intraday and “1D” timeframes only. For timeframes longer than “1D”, more complex logic is necessary. The script throws a runtime error if the chart timefrmae is greater than one day.

We subtract [timenow](https://www.tradingview.com/pine-script-reference/v6/#var_timenow) from [time\_close](https://www.tradingview.com/pine-script-reference/v6/#var_time_close) to calculate the time remaining in the current bar, and then display the result in a table.

Because Pine scripts run only when there is a chart update, countdown timers do not usually update every second. The script refreshes more often on symbols with higher liquidity.

![image](https://www.tradingview.com/pine-script-docs/_astro/Times-dates-sessions-How-can-i-implement-a-countdown-timer-1.f7Zg0trE_Z1bA1wA.webp)

**Note that:**

-   We use the [str.format\_time()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.format_time) function to present the timestamp in a format similar to the price scale countdown timer. The function uses a conditional format so that we display hours only if the time remaining is one hour or greater.
-   The built-in bar countdown uses a background the same color as the current candle. Pine scripts do not have access to the chart candle color settings, but if the user sets the correct colors in the script settings, our countdown displays in the same way.
-   We use a custom function to analyze the luminance of the background colors and decide whether black or white text has the better contrast.

## [How can I get the week of the month?](https://www.tradingview.com/#how-can-i-get-the-week-of-the-month)

Counting the week of the month in which the current bar occurs is not always straightforward. Some symbols trade overnight, so the time of the bar open is technically the previous day to the bar close, and sometimes the previous week. Because [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), and similar variables use [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) (the time of the bar open) in their calculations, they can give unexpected results. The following example script, which uses these variables, gives unexpected results on some symbols such as US futures charts. For example, it increments the number of weeks on a Tuesday if the first trading day of the month is a Monday.

The following amended script version uses the functions [weekofyear()](https://www.tradingview.com/pine-script-reference/v6/#fun_weekofyear) and [month()](https://www.tradingview.com/pine-script-reference/v6/#fun_month) instead of the equivalent variables, and evaluates the [time\_tradingday](https://www.tradingview.com/pine-script-reference/v6/#var_time_tradingday) variable, which, unlike [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), returns the beginning time *of the trading day* that the bar belongs to. Using this variable, and fixing the time zone to “UTC”, avoids problems with sessions that span days.

While the preceding examples are useful for understanding the difference between [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) and [time\_tradingday](https://www.tradingview.com/pine-script-reference/v6/#var_time_tradingday), the simplest solution is to use the [timeframe.change()](https://www.tradingview.com/pine-script-reference/v6/#fun_timeframe.change) function, which detects changes in a given timeframe. We can rewrite the boolean conditions in our example script as follows:

**Note that:**

-   All versions of the script reset the number of weeks at the beginning of the month, then increment the count each new week.
-   These scripts do not plot anything on timeframes of one month or greater.
-   In Pine V5 and below, scripts can assign values of type “float” and “int” to a boolean variable. A value of zero is equivalent to false, and any other value to true. In later versions of Pine, scripts can assign only boolean values to boolean variables. So in V5, this code works: `bool isNewMonth = ta.change(month)` but in later versions this equivalent code is needed: `bool isNewMonth = ta.change(month) != 0`.
