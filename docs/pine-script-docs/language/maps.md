---
source: https://www.tradingview.com/pine-script-docs/language/maps
title: Maps
exported_at: 2026-02-06T10:53:16.434Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Language](https://www.tradingview.com/pine-script-docs/language/execution-model) / Maps

# [Maps](https://www.tradingview.com/#maps)

## [Introduction](https://www.tradingview.com/#introduction)

Pine Script *maps* are [collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) that store data in *key-value pairs*. They enable scripts to collect multiple values or references in a single location and associate those elements with specific *unique values (keys)*.

In contrast to [arrays](https://www.tradingview.com/pine-script-docs/language/arrays/) and [matrices](https://www.tradingview.com/pine-script-docs/language/matrices/), maps are *unordered* collections. Scripts do not access a map’s value elements by traversing an internal index. Instead, they quickly access values by using the *keys* from the collection’s key-value pairs as *lookup indices*.

A map’s key elements must be of a [value type](https://www.tradingview.com/pine-script-docs/language/type-system/#value-types), including any *fundamental type* or [enum type](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types). Maps *do not* allow the IDs of any [reference type](https://www.tradingview.com/pine-script-docs/language/type-system/#reference-types) as keys, but they do allow those IDs as *value elements*. Note that, as with other collections, maps cannot directly store the IDs of other collections. However, their value elements can store references to objects of [user-defined types](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) that have collection-type fields. See the [Maps of other collections](https://www.tradingview.com/pine-script-docs/language/maps/#maps-of-other-collections) section to learn more.

Similar to arrays and matrices, maps can contain up to 100,000 elements in total. However, because each key-value pair in a map consists of *two* elements (a *unique key* and associated *value*), the maximum number of key-value pairs that a map can contain is 50,000.

## [Declaring a map](https://www.tradingview.com/#declaring-a-map)

Pine Script uses the following syntax for map declarations:

Where `<keyType, valueType>` is the *type template* that defines the types of *key elements* and *value elements* that the map can contain, and `<expression>` is an expression that returns either the *reference (ID)* of a map or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). See the [Collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) section of the [Type system](https://www.tradingview.com/pine-script-docs/language/type-system/) page to learn about type templates.

When initializing a map variable using [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), programmers must prefix the variable declaration with the [map](https://www.tradingview.com/pine-script-reference/v6/#type_map) keyword followed by a type template to explicitly define the variable’s *type identifier* (e.g., `map<int, float>` for a variable that can reference a map of “int” key elements and “float” value elements).

The following line of code declares a `myMap` variable with an initial reference of [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). The variable declaration includes the type identifier `map<string, float>`, which tells the compiler that the variable can accept the ID of a map containing “string” keys and corresponding “float” values:

If a map variable is not initialized with [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), specifying the type identifier is optional, because the compiler can automatically determine the variable’s accepted type from the assigned map ID.

For example, the following line calls `map.new<string, float>()` to create an empty map that stores “string” keys and “float” values, then assigns the resulting ID to the `myMap` variable. An explicit type identifier is optional in this variable declaration, because the compiler uses the assigned ID to determine that the variable’s type is `map<string, float>`:

### [Using ​`var`​ and ​`varip`​ keywords](https://www.tradingview.com/#using-var-and-varip-keywords)

Users can include the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) or [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) keywords to instruct their scripts to declare a map variable on only one bar instead of on every execution of the variable’s scope. Variables that use these keywords point to the same map instances on each script execution until explicitly reassigned.

For example, this script declares a `colorMap` variable to reference a map that holds pairs of [string](https://www.tradingview.com/pine-script-reference/v6/#type_string) keys and [color](https://www.tradingview.com/pine-script-reference/v6/#type_color) values on the first chart bar. The script plots a calculated `oscillator` series in a separate pane. It uses the “color” values put into the map on the *first* bar to color the plot on *every* bar:

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Declaring-a-map-Using-var-and-varip-keywords-1.DMKyDQUN_ZNaztD.webp)

## [Reading and writing](https://www.tradingview.com/#reading-and-writing)

### [Putting and getting key-value pairs](https://www.tradingview.com/#putting-and-getting-key-value-pairs)

The [map.put()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.put) function is one that map users will utilize quite often, as it’s the primary method to put a new key-value pair into a map. It associates the `key` argument with the `value` argument in the call and adds the pair to the `id` map.

If the `key` argument in the [map.put()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.put) call already exists in the map’s [keys](https://www.tradingview.com/pine-script-reference/v6/#fun_map.keys), the new pair passed into the function will **replace** the existing one.

To retrieve the value from a map `id` associated with a given `key`, use [map.get()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.get). This function returns the value if the `id` map [contains](https://www.tradingview.com/pine-script-reference/v6/#fun_map.contains) the `key`. Otherwise, it returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

The following example calculates the difference between the [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index) values from when [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) was last rising and falling over a given `length` with the help of [map.put()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.put) and [map.get()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.get) methods. The script puts a `("Rising", bar_index)` pair into the `data` map when the price is rising and puts a `("Falling", bar_index)` pair into the map when the price is falling. It then puts a pair containing the “Difference” between the “Rising” and “Falling” values into the map and plots that pair’s value on the chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Reading-and-writing-Putting-and-getting-key-value-pairs-1.CnULguMa_ZMFlOi.webp)

Note that:

-   This script replaces the values associated with the “Rising”, “Falling”, and “Difference” keys on successive [map.put()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.put) method calls, as each of these keys is unique and can only appear once in the `data` map.
-   Replacing the pairs in a map does not change the internal *insertion order* of its keys. We discuss this further in the [next section](https://www.tradingview.com/pine-script-docs/language/maps/#inspecting-keys-and-values).

Similar to working with other collections, when putting the reference for an instance of a *special type* ([line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), or [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point)) or a [user-defined type](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) into a map, it’s important to note the inserted pair’s `value` refers to that same object without copying it. Modifying the object referenced by a key-value pair directly modifies the *original* object.

For example, this script contains a custom `ChartData` type with `o`, `h`, `l`, and `c` fields. On the first chart bar, the script declares a `myMap` variable and adds the pair `("A", myData)`, where `myData` is a `ChartData` instance with initial field values of `na`. It adds the pair `("B", myData)` to `myMap` and updates the object from this pair on every bar via the user-defined `update()` method.

Each change to the object corresponding to the “B” key affects the one referenced by the pair with the “A” key, as shown by the candle plot of the “A” object’s fields:

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Reading-and-writing-Putting-and-getting-key-value-pairs-2.wNHX2-4R_Z21EdVP.webp)

Note that:

-   This script would behave differently if it passed a copy of `myData` into each [map.put()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.put) call. For more information, see the [Copying objects](https://www.tradingview.com/pine-script-docs/language/objects/#copying-objects) section of the [Objects](https://www.tradingview.com/pine-script-docs/language/objects/) page.

### [Inspecting keys and values](https://www.tradingview.com/#inspecting-keys-and-values)

#### [​`map.keys()`​ and ​`map.values()`​](https://www.tradingview.com/#mapkeys-and-mapvalues)

To retrieve all keys and values put into a map, use [map.keys()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.keys) and [map.values()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.values). These functions copy all keys/values within an `id` map to a new [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) object. Modifying the array returned from either of these functions does not affect the `id` map.

Although maps are *unordered* collections, Pine Script internally maintains the *insertion order* of a map’s key-value pairs. As a result, the [map.keys()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.keys) and [map.values()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.values) functions always return [arrays](https://www.tradingview.com/pine-script-docs/language/arrays/) with their elements ordered based on the `id` map’s insertion order.

The script below demonstrates this by displaying the key and value arrays from an `m` map in a [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) once every 50 bars. As we see on the chart, the order of elements in each array returned by `m.keys()` and `m.values()` aligns with the insertion order of the key-value pairs in `m`:

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Reading-and-writing-Inspecting-keys-and-values-1.BtySOORc_ZqH8ET.webp)

Note that:

-   The value with the “First” key is a random whole number between 0 and 100. The “Second” value is one greater than the “First”, and the “Third” value is one greater than the “Second”.

It’s important to note a map’s internal insertion order **does not** change when replacing its key-value pairs. The locations of the new elements in the [map.keys()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.keys) and [map.values()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.values) arrays will be the same as the old elements in such cases. The only exception is if the script completely [removes](https://www.tradingview.com/pine-script-docs/language/maps/#removing-key-value-pairs) the key beforehand.

Below, we’ve added a line of code that calls [map.put()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.put) as a method to insert a new value with the “Second” key into the `m` map, overwriting the previous value associated with that key. Although the script puts this new key-value pair into the map *after* the inserting one with the “Third” key, the pair’s key and value are still second in the `keys` and `values` arrays, because the key is already present in the map *before* the new call:

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Reading-and-writing-Inspecting-keys-and-values-2.CRhK5y_B_Z25ivPS.webp)

#### [​`map.contains()`​](https://www.tradingview.com/#mapcontains)

To check if a specific `key` exists within an `id` map, use [map.contains()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.contains). This function is a convenient alternative to calling [array.includes()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.includes) on the [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) returned from [map.keys()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.keys).

For example, this script checks if various keys exist within an `m` map, then displays the results in a [label](https://www.tradingview.com/pine-script-reference/v6/#type_label):

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Reading-and-writing-Inspecting-keys-and-values-3.BFc856qo_2slIVc.webp)

### [Removing key-value pairs](https://www.tradingview.com/#removing-key-value-pairs)

To remove a specific key-value pair from an `id` map, use [map.remove()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.remove). This function removes the `key` and its associated value from the map while preserving the insertion order of other key-value pairs. It returns the removed value if the map [contained](https://www.tradingview.com/pine-script-docs/language/maps/#mapcontains) the specified `key`. Otherwise, it returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

To remove all key-value pairs from an `id` map at once, use [map.clear()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.clear).

The following script creates a new `m` map, [puts](https://www.tradingview.com/pine-script-docs/language/maps/#putting-and-getting-key-value-pairs) key-value pairs into the map, uses a [map.remove()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.remove) method call within a loop to remove each valid `key` listed in the `removeKeys` array, then calls [map.clear()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.clear) as a method to remove all remaining key-value pairs. The script uses a custom `debugLabel()` method to display the [map.size()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.size), [map.keys()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.keys), and [map.values()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.values) results for the map after each change:

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Reading-and-writing-Removing-key-value-pairs-1.vUrgRJdK_Z11m7iy.webp)

Note that:

-   Not all strings in the `removeKeys` array are present in the keys of the map. Attempting to remove non-existent keys (“F”, “a”, and the second “B” in this example) has no effect on a map’s contents.

### [Combining maps](https://www.tradingview.com/#combining-maps)

Scripts can combine two maps via [map.put\_all()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.put_all). This function puts *all* key-value pairs from the `id2` map, in their insertion order, into the `id1` map. As with [map.put()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.put), if any keys in `id2` are also present in `id1`, this function **replaces** the key-value pairs that contain those keys without affecting their initial insertion order.

This example contains a user-defined `hexMap()` function that maps decimal [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) keys to [string](https://www.tradingview.com/pine-script-reference/v6/#type_string) representations of their [hexadecimal](https://en.wikipedia.org//wiki/Hexadecimal) forms. The script uses this function to create two maps, `mapA` and `mapB`, then calls [map.put\_all()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.put_all) as a method to put all key-value pairs from `mapB` into `mapA`.

The script uses a custom `debugLabel()` function to display labels showing the [keys](https://www.tradingview.com/pine-script-reference/v6/#fun_map.keys) and [values](https://www.tradingview.com/pine-script-reference/v6/#fun_map.values) of `mapA` and `mapB`, then another label displaying the contents of `mapA` after putting all key-value pairs from `mapB` into it:

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Reading-and-writing-Combining-maps-1.pxWmo3rc_Z1eFido.webp)

## [Looping through a map](https://www.tradingview.com/#looping-through-a-map)

There are several ways scripts can iteratively access the keys and values in a map. For example, one could loop through the [map.keys()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.keys) array and use [map.get()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.get) the value for each key, like so:

However, we recommend using a [\`for…in\` loop](https://www.tradingview.com/pine-script-docs/language/loops/#forin-loops) directly on a map, as it iterates over the map’s key-value pairs in their insertion order, returning a tuple containing the next pair’s key and value on each iteration.

For example, this line of code loops through each key and value in `thisMap`, starting from the first key-value pair put into it:

Let’s use this structure to write a script that displays a map’s key-value pairs in a [table](https://www.tradingview.com/pine-script-reference/v6/#type_table). In the example below, we’ve defined a custom `toTable()` method that creates a [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), then uses a `for...in` loop to iterate over the map’s key-value pairs and populate the table’s cells. The script uses this method to visualize a map containing `length`\-bar averages of price and volume data:

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Looping-through-a-map-1.CTALDkOv_261pAn.webp)

## [Copying a map](https://www.tradingview.com/#copying-a-map)

### [Shallow copies](https://www.tradingview.com/#shallow-copies)

Scripts can make a *shallow copy* of an `id` map by using the [map.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.copy) function. Modifications to a shallow copy do not affect the original `id` map or its internal insertion order.

For example, this script constructs an `m` map with the keys “A”, “B”, “C”, and “D” assigned to four random values between 0 and 10. It then creates an `mCopy` map as a shallow copy of the `m` map and updates the values associated with its keys. The script displays the key-value pairs from the two maps on the chart using our custom `debugLabel()` method:

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Copying-a-map-Shallow-copies-1.e7-GYyqa_2eTTgn.webp)

### [Deep copies](https://www.tradingview.com/#deep-copies)

While a [shallow copy](https://www.tradingview.com/pine-script-docs/language/maps/#shallow-copies) will suffice when copying maps that have values of a [fundamental type](https://www.tradingview.com/pine-script-docs/language/type-system/#types) or [enum type](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types), it’s crucial to understand that shallow copies of a map with elements of a *reference type* ([line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) or a [UDT](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types)) point to the same objects as the original. Modifying the objects referenced by a shallow copy’s elements affect the objects referenced by the original map and vice versa.

To ensure changes to objects referenced by a copied map do not affect instances referenced in other locations, one can make a *deep copy* by creating a new map with key-value pairs containing copies of each value in the original map.

This example creates an `original` map to store [string](https://www.tradingview.com/pine-script-reference/v6/#type_string) key elements and [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) value elements, then [puts](https://www.tradingview.com/pine-script-docs/language/maps/#putting-and-getting-key-value-pairs) a key-value pair into it. The script copies the map to a `shallow` variable via the built-in [map.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.copy) method, then to a `deep` variable using a custom `deepCopy()` method.

As we see from the chart, changes to the label retrieved from the `shallow` copy also affect the instance referenced by the `original` map, but changes to the one from the `deep` copy do not:

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Copying-a-map-Deep-copies-1.DxdX2Bvp_23djFR.webp)

Note that:

-   The `deepCopy()` method loops through the `original` map, copying each `value` and [putting](https://www.tradingview.com/pine-script-docs/language/maps/#putting-and-getting-key-value-pairs) key-value pairs containing the copies into a new map instance.

## [Scope and history](https://www.tradingview.com/#scope-and-history)

As with other collections in Pine, map variables leave historical trails on each bar, allowing a script to access past map instances assigned to a variable using the history-referencing operator [\[\]](https://www.tradingview.com/pine-script-reference/v6/#op_%5B%5D). Scripts can also assign maps to global variables and interact with them from the scopes of [user-defined functions](https://www.tradingview.com/pine-script-docs/language/user-defined-functions/), [methods](https://www.tradingview.com/pine-script-docs/language/methods/#user-defined-methods), and [conditional structures](https://www.tradingview.com/pine-script-docs/language/conditional-structures/).

As an example, this script uses a global map and its history to calculate an aggregate set of [EMAs](https://www.tradingview.com/support/solutions/43000592270/). It declares a `globalData` map of [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) keys and [float](https://www.tradingview.com/pine-script-reference/v6/#type_float) values, where each key in the map corresponds to the length of each EMA calculation. The user-defined `update()` function calculates each `key`\-length EMA by mixing the values from the `previous` map assigned to `globalData` with the current `source` value.

The script plots the maximum and minimum values in the global map’s [map.values()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.values) array and the value from `globalData.get(50)` (i.e., the 50-bar EMA):

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Scope-and-history-1.D57XNJl__ZkKAgd.webp)

## [Maps of other collections](https://www.tradingview.com/#maps-of-other-collections)

Maps cannot directly store references to other maps, [arrays](https://www.tradingview.com/pine-script-docs/language/arrays/), or [matrices](https://www.tradingview.com/pine-script-docs/language/matrices/) as value elements, but they can hold references to objects of a [user-defined type](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) whose fields can reference other collections.

For example, suppose we want to create a “2D” map that uses [string](https://www.tradingview.com/pine-script-reference/v6/#type_string) keys to access *nested maps* that hold pairs of [string](https://www.tradingview.com/pine-script-reference/v6/#type_string) keys and [float](https://www.tradingview.com/pine-script-reference/v6/#type_float) values. Since maps cannot directly reference other collections, we will first create a *wrapper type* with a field to reference a `map<string, float>` instance, like so:

With our `Wrapper` type defined, we can create maps containing [string](https://www.tradingview.com/pine-script-reference/v6/#type_string) keys and `Wrapper` references as values, where the `data` field of each object referenced by the map points to a `map<string, float>` instance:

The script below uses this concept to construct a map to reference other maps that hold OHLCV data requested from multiple tickers. The user-defined `requestData()` function requests price and volume data from a ticker, creates a `<string, float>` map, [puts](https://www.tradingview.com/pine-script-docs/language/maps/#putting-and-getting-key-value-pairs) the data into it, then returns a `Wrapper` instance containing the new map.

The script puts the results from each call to `requestData()` into the map referenced by the `mapOfMaps` variable, creates a string representation of the nested maps with a user-defined `toString()` method, then displays the string on the chart using a [label](https://www.tradingview.com/pine-script-reference/v6/#type_label):

![image](https://www.tradingview.com/pine-script-docs/_astro/Maps-Maps-of-other-collections-1.DtwJ2MOI_Z172Q8n.webp)
