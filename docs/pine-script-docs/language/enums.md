---
source: https://www.tradingview.com/pine-script-docs/language/enums
title: Enums
exported_at: 2026-02-06T10:53:14.913Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Language](https://www.tradingview.com/pine-script-docs/language/execution-model) / Enums

# [Enums](https://www.tradingview.com/#enums)

## [Introduction](https://www.tradingview.com/#introduction)

Pine Script Enums, otherwise known as *enumerations*, *enumerated types*, or [enum types](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types), are unique data types with all possible values (*members*) explicitly defined by the programmer in advance. They provide a human-readable, expressive way to declare distinct sets of *predefined values* that variables, conditional expressions, and [collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) can accept, allowing more strict control over the values used in a script’s logic.

## [Declaring an enum](https://www.tradingview.com/#declaring-an-enum)

To declare an enum, use the [enum](https://www.tradingview.com/pine-script-reference/v6/#kw_enum) keyword with the following syntax:

Each **field** in the enum represents a unique, *named member* (value) of the [enum type](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types). Users can specify optional “const string” **titles** for enum fields to add extra information about what their values represent. If the programmer does not specify a field’s title, its title is the “string” representation of its name. [Enum inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/#enum-input) display enum field titles within their dropdown menus in a script’s “Settings/Inputs” tab. Scripts can also retrieve enum field titles using the [str.tostring()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring) function, allowing their use in additional calculations. See [this section](https://www.tradingview.com/pine-script-docs/language/enums/#utilizing-field-titles) below for more information.

While the above syntax may look similar to the syntax for declaring [user-defined types (UDTs)](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types), it’s crucial to understand that [enum types](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types) and [UDTs](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) serve different purposes. Scripts use [UDTs](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) to create [objects](https://www.tradingview.com/pine-script-docs/language/objects/) with “series” fields that can hold values of *any* specified type. In contrast, enums are distinct groups of “const” fields representing the specific, *predefined values* of the same *unique* type. Scripts can use these types to define identifiers and [collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) that allow only a limited set of possible values.

For example, this code block declares a `Signal` enum with three fields: `buy`, `sell`, and `neutral`. Each field represents a distinct member (possible value) of the `Signal` [enum type](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types). Any variable declared with this type accepts only these members or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na):

Note that:

-   The `Signal` identifier represents the enum’s name, which signifies the *unique type* to which the fields belong.
-   We use the `//@enum` and `//@field` [annotations](https://www.tradingview.com/pine-script-docs/language/script-structure/#compiler-annotations) to document the meaning of the enum and its members in the code.
-   Unlike the `buy` and `sell` fields, the `neutral` field does not include a specified title. Therefore, its title is the “string” representation of its *name* (`"neutral"`).

To retrieve a member of an enum, use *dot notation* syntax on the enum name. For example, the following expression retrieves the `fieldName` member of the `enumName` type:

As with other types, scripts can assign enum members to variables, function parameters, and [UDT](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) fields, enabling strict control over their allowed values.

For instance, the code line below declares a `mySignal` variable whose value is the `neutral` member of the `Signal` enum. Any value assigned to this variable later must also be of the same [enum type](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types):

Note that the above line does not require specifying the variable’s *type* as `Signal`, because the compiler can automatically determine that information from the assigned value. However, if we use [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) as the initial value instead, we must include `Signal` as the variable’s type keyword to specify that `mySignal` accepts members of the `Signal` type:

## [Using enums](https://www.tradingview.com/#using-enums)

Scripts can compare enum members with the [\==](https://www.tradingview.com/pine-script-reference/v6/#op_==) and [!=](https://www.tradingview.com/pine-script-reference/v6/#op_!=) operators and use the results of those comparisons in [conditional structures](https://www.tradingview.com/pine-script-docs/language/conditional-structures/), allowing the convenient creation of logical patterns with a reduced risk of unintended values or operations.

The following example declares an `OscType` enum with three fields representing different oscillator choices: `rsi`, `mfi`, and `cci`. The `calcOscillator()` function compares the `OscType` members within a [switch](https://www.tradingview.com/pine-script-reference/v6/#kw_switch) structure to determine which `ta.*()` function it uses to calculate an oscillator. The script calls `calcOscillator()` using the value from an [enum input](https://www.tradingview.com/pine-script-docs/concepts/inputs/#enum-input) as the `selection` argument, and then plots the returned oscillator value on the chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/Enums-Using-enums-1.nGh65GZL_1UbRFt.webp)

Note that:

-   The `selection` parameter of the `calcOscillator()` function can accept one of only *four* possible values: `OscType.rsi`, `OscType.mfi`, `OscType.cci`, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).
-   The “Oscillator type” input in the script’s “Settings/Inputs” tab displays all `OscType` field titles in its dropdown menu. See the [Enum input](https://www.tradingview.com/pine-script-docs/concepts/inputs/#enum-input) section of the [Inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/) page to learn more.

It’s crucial to note that each declared enum represents a *unique* type. Scripts **cannot** compare members of different enums or use such members in expressions requiring a specific [enum type](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types), even if the fields have identical names and titles.

In this example, we added an `OscType2` enum to the above script and changed the `oscInput` variable to use a member of that enum. The script now causes a *compilation error*, because it cannot use a member of the `OscType2` enum as the `selection` argument in the `calcOscillator()` call:

### [Utilizing field titles](https://www.tradingview.com/#utilizing-field-titles)

The “string” titles of an enum’s fields allow programmers to add extra information to each member. These field titles appear within a dropdown input in the script’s “Settings/Inputs” tab when the script uses the [input.enum()](https://www.tradingview.com/pine-script-reference/v6/#fun_input.enum) function.

Scripts can also use enum field titles in their calculations and logic. To access the title of an enum member, use the [str.tostring()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring) function on the member.

The following example combines the titles from members of two separate enums to create a ticker identifier for a data request. The script declares two enums, `Exchange` and `Pair`, whose fields represent *exchange* and *currency pair* names. It creates two [enum inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/#enum-input) using these enums, and assigns their values to the `exchangeInput` and `pairInput` variables. The script uses [str.tostring()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring) on those variables to retrieve the selected titles, and then [concatenates](https://www.tradingview.com/pine-script-docs/concepts/strings/#concatenation) the results to form the “Exchange:Symbol” pair for the [request.security()](https://www.tradingview.com/pine-script-reference/v6/#fun_request.security) call:

![image](https://www.tradingview.com/pine-script-docs/_astro/Enums-Using-enums-Utilizing-field-titles-1.AzP84EB1_1aSLkU.webp)

Note that:

-   None of the members of the `Exchange` or `Pair` enums have specified titles. Therefore, each field’s title is the “string” representation of its name, as shown by the script’s [enum inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/#enum-input).
-   Calling the [str.tostring()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring) function on an enum field is the **only** way to retrieve its title for additional calculations. The [str.format()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.format) and `log.*()` functions *cannot* accept enum members. To use a field’s title in a string formatting function, call [str.tostring()](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring) on the field first, then pass the resulting “string” to the function.

## [Collecting enum members](https://www.tradingview.com/#collecting-enum-members)

Pine Script [collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) ([arrays](https://www.tradingview.com/pine-script-docs/language/arrays/), [matrices](https://www.tradingview.com/pine-script-docs/language/matrices/), and [maps](https://www.tradingview.com/pine-script-docs/language/maps/)) can store enum members, allowing strict control over the values they can contain. To create a collection of enum members, include the enum’s *name* in the *type template* of the `*.new*()` function from the collection’s namespace (e.g., [array.new<type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.new%3Ctype%3E)).

For example, the following code block creates an empty [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) object to store members of a `FooBar` enum. The only values that the array can contain are `FooBar.foo`, `FooBar.bar`, `FooBar.baz`, and [na](https://www.tradingview.com/pine-script-reference/v6/#var_na):

Enums are particularly helpful when working with [maps](https://www.tradingview.com/pine-script-docs/language/maps/), as unlike other *non-fundamental* [types](https://www.tradingview.com/pine-script-docs/language/type-system/#types), scripts can declare [maps](https://www.tradingview.com/pine-script-docs/language/maps/) with *keys* of an [enum type](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types), enabling strict control over all possible keys allowed in their key-value pairs.

The following example uses a [map](https://www.tradingview.com/pine-script-reference/v6/#type_map) with enum keys and “int” values to track and count signal states across chart bars. The script’s `Signal` enum contains five fields representing specific named states. The `signalCounters` [map](https://www.tradingview.com/pine-script-reference/v6/#type_map) uses the `Signal` name as the *first keyword* in its type template to specify that it can accept only `Signal` members as keys.

The script uses a [switch](https://www.tradingview.com/pine-script-reference/v6/#kw_switch) structure to calculate a `signalState` variable whose value is a member of the `Signal` enum, which it uses to determine the counter value to update in the `signalCounters` map. It constructs a “string” to represent the key-value pairs of the [map](https://www.tradingview.com/pine-script-reference/v6/#type_map) and displays the result in a single-cell [table](https://www.tradingview.com/pine-script-reference/v6/#type_table) on the last chart bar:

![image](https://www.tradingview.com/pine-script-docs/_astro/Enums-Collecting-enums-1.ZTw8lVuz_1tEOAf.webp)

Note that:

-   The `signalCounters` map can contain up to *six* key-value pairs, as the `Signal` enum has *five* predefined values, plus a possible value of [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), and [maps](https://www.tradingview.com/pine-script-docs/language/maps/) cannot contain *repetitive* keys.
-   The script declares the `signalCounters` variable using the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword, signifying that the assigned [map](https://www.tradingview.com/pine-script-reference/v6/#type_map) instance persists across executions.
-   On the first chart bar, the script uses five [map.put()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.put) calls to establish the *insertion order* of keys in the `signalCounters` map. See [this section](https://www.tradingview.com/pine-script-docs/language/maps/#mapkeys-and-mapvalues) of the [Maps](https://www.tradingview.com/pine-script-docs/language/maps/) page for more information.
-   To minimize *resource usage*, the script declares the `infoTable` variable and initializes the referenced table’s cell only on the *first bar*, and then updates the cell’s text on the *latest bar*. See the [Reducing drawing updates](https://www.tradingview.com/pine-script-docs/writing/profiling-and-optimization/#reducing-drawing-updates) section of the [Profiling and optimization](https://www.tradingview.com/pine-script-docs/writing/profiling-and-optimization/) page to learn more.

## [Shadowing](https://www.tradingview.com/#shadowing)

In contrast to [user-defined types (UDTs)](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types), which can have names that *shadow* some built-in types or namespaces, enum types require *unique* names that do **not** match any built-in types or namespaces.

For example, this code declares four enums named `Syminfo`, `syminfo`, `polyline`, and `ta`. The last three all cause a compilation error because their names match built-in namespaces:
