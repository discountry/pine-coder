---
source: https://www.tradingview.com/pine-script-docs/language/objects
title: Objects
exported_at: 2026-02-06T10:53:14.487Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Language](https://www.tradingview.com/pine-script-docs/language/execution-model) / Objects

# [Objects](https://www.tradingview.com/#objects)

## [Introduction](https://www.tradingview.com/#introduction)

Pine Script objects are instances of *user-defined types* (UDTs). They are the equivalent of variables containing parts called *fields*, each able to hold independent values that can be of various types.

Experienced programmers can think of UDTs as methodless classes. They allow users to create custom types that organize different values under one logical entity.

## [Creating objects](https://www.tradingview.com/#creating-objects)

Before an object can be created, its type must be defined. The [User-defined types](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) section of the [Type system](https://www.tradingview.com/pine-script-docs/language/type-system/) page explains how to do so.

Let’s define a `pivotPoint` type to hold pivot information:

Note that:

-   We use the [type](https://www.tradingview.com/pine-script-reference/v6/#kw_type) keyword to declare the creation of a UDT.
-   We name our new UDT `pivotPoint`.
-   After the first line, we create a local block containing the type and name of each field.
-   The `x` field will hold the x-coordinate of the pivot. It is declared as an “int” because it will hold either a timestamp or a bar index of “int” type.
-   `y` is a “float” because it will hold the pivot’s price.
-   `xloc` is a field that will specify the units of `x`: [xloc.bar\_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc%7Bdot%7Dbar_index) or [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc%7Bdot%7Dbar_time). We set its default value to [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc%7Bdot%7Dbar_time) by using the `=` operator. When an object is created from that UDT, its `xloc` field will thus be set to that value.

Now that our `pivotPoint` UDT is defined, we can proceed to create objects from it. We create objects using the UDT’s `new()` built-in method. To create a new `foundPoint` object from our `pivotPoint` UDT, we use:

We can also specify field values for the created object using the following:

Or the equivalent:

At this point, the `foundPoint` object’s `x` field will contain the value of the [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) built-in when it is created, `y` will contain the value of [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) and the `xloc` field will contain its default value of [xloc.bar\_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc%7Bdot%7Dbar_time) because no value was defined for it when creating the object.

Object placeholders can also be created by declaring [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) object names using the following:

This example displays a label where high pivots are detected. The pivots are detected `legsInput` bars after they occur, so we must plot the label in the past for it to appear on the pivot:

Take note of this line from the above example:

This could also be written using the following:

When using the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword while declaring a variable assigned to an object of a [user-defined type](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types), the keyword automatically applies to all the object’s fields:

It’s important to note that assigning an object to a variable that uses the [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) keyword does *not* automatically allow the object’s fields to persist without rolling back on each *intrabar* update. One must apply the keyword to each desired field in the type declaration to achieve this behavior. For example:

Note that:

-   We used the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword to specify that the `Counter` object assigned to the `counter` variable persists throughout the script’s execution.
-   The `bars` field rolls back on realtime bars, whereas the `ticks` field does not since we included [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) in its declaration.

## [Changing field values](https://www.tradingview.com/#changing-field-values)

The value of an object’s fields can be changed using the [:=](https://www.tradingview.com/pine-script-docs/language/operators/#-reassignment-operator) reassignment operator.

This line of our previous example:

Could be written using the following:

## [Collecting objects](https://www.tradingview.com/#collecting-objects)

Pine Script *collections* ([arrays](https://www.tradingview.com/pine-script-docs/language/arrays/), [matrices](https://www.tradingview.com/pine-script-docs/language/matrices/), and [maps](https://www.tradingview.com/pine-script-docs/language/maps/)) can contain references to UDT objects, enabling programmers to add virtual dimensions to their data structures. To create a collection of a user-defined type, call the collection type’s `*.new*()` function with the UDT name in the function’s *type template*.

The following line of code declares a variable that holds the ID of an empty [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) that can store references to objects of a `pivotPoint` user-defined type:

To explicitly declare the type of a variable as an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array), [matrix](https://www.tradingview.com/pine-script-reference/v6/#type_matrix), or [map](https://www.tradingview.com/pine-script-reference/v6/#type_map) of a [user-defined type](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types), prefix the variable declaration with collection’s *type keyword* followed by its *type template*. For example:

See the [Collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) section of the [Type system](https://www.tradingview.com/pine-script-docs/language/type-system/) page to learn about type templates.

Let’s use what we have learned to create a script that detects high pivot points. The script first collects historical pivot information in an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array). It then loops through the array on the last historical bar, creating a label for each pivot and connecting the pivots with lines:

![image](https://www.tradingview.com/pine-script-docs/_astro/Objects-CollectingObjects-1.Or5ovJGC_Zw2Kvh.webp)

## [Copying objects](https://www.tradingview.com/#copying-objects)

In Pine, objects are assigned by reference. When an existing object is assigned to a new variable, both point to the same object.

In the example below, we create a `pivot1` object and set its `x` field to 1000. Then, we declare a `pivot2` variable containing the reference to the `pivot1` object, so both point to the same instance. Changing `pivot2.x` will thus also change `pivot1.x`, as both refer to the `x` field of the same object:

To create a copy of an object that is independent of the original, we can use the built-in `copy()` method in this case.

In this example, we declare the `pivot2` variable referring to a copied instance of the `pivot1` object. Now, changing `pivot2.x` will not change `pivot1.x`, as it refers to the `x` field of a separate object:

It’s important to note that the built-in `copy()` method produces a *shallow copy* of an object. If an object contains fields that reference objects of user-defined types or built-in *special types* ([array](https://www.tradingview.com/pine-script-reference/v6/#type_array), [matrix](https://www.tradingview.com/pine-script-reference/v6/#type_matrix), [map](https://www.tradingview.com/pine-script-reference/v6/#type_map), [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point), [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint), or [volume\_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row)), those fields in a shallow copy of the object will point to the same instances as the original.

In the following example, we have defined an `InfoLabel` type with a label as one of its fields. The script instantiates a `shallow` copy of the `parent` object, then calls a user-defined `set()` [method](https://www.tradingview.com/pine-script-docs/language/methods/) to update the `info` and `lbl` fields of each object. Since the `lbl` field of both objects points to the same label instance, changes to this field in either object affect the other:

To produce a *deep copy* of an object with all of its special type fields pointing to independent instances, we must explicitly copy those fields as well.

In this example, we have defined a `deepCopy()` method that instantiates a new `InfoLabel` object with its `lbl` field pointing to a copy of the original’s field. Changes to the `deep` copy’s `lbl` field will not affect the `parent` object, as it points to a separate instance:

## [Shadowing](https://www.tradingview.com/#shadowing)

To avoid potential conflicts in the eventuality where namespaces added to Pine Script in the future would collide with UDT names in existing scripts; as a rule, UDT names shadow the language’s namespaces. For example, a UDT can have the same name as some built-in types, such as [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) or [table](https://www.tradingview.com/pine-script-reference/v6/#type_table).

However, scripts cannot use the following keywords for [fundamental types](https://www.tradingview.com/pine-script-docs/language/type-system/#types) as names for UDTs: [int](https://www.tradingview.com/pine-script-reference/v6/#type_int), [float](https://www.tradingview.com/pine-script-reference/v6/#type_float), [string](https://www.tradingview.com/pine-script-reference/v6/#type_string), [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool), and [color](https://www.tradingview.com/pine-script-reference/v6/#type_color).
