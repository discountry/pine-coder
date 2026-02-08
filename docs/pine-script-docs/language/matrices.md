---
source: https://www.tradingview.com/pine-script-docs/language/matrices
title: Matrices
exported_at: 2026-02-06T10:53:16.152Z
---

[User Manual](https://www.tradingview.com/pine-script-docs) / [Language](https://www.tradingview.com/pine-script-docs/language/execution-model) / Matrices

# [Matrices](https://www.tradingview.com/#matrices)

## [Introduction](https://www.tradingview.com/#introduction)

Pine Script *matrices* are [collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) that store values or references in a rectangular format. They are the equivalent of two-dimensional [arrays](https://www.tradingview.com/pine-script-docs/language/arrays/) with functions and methods for inspection, modification, and advanced calculations. As with arrays, all elements within a matrix must be of the same [built-in type](https://www.tradingview.com/pine-script-docs/language/type-system/#types), [user-defined type](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types), or [enum type](https://www.tradingview.com/pine-script-docs/language/type-system/#enum-types).

Matrices store elements using *two* separate indices. One index specifies which *row* contains the element, and the other specifies the element’s *column*. Both indices start at 0 and extend to one less than the total number of rows/columns in the matrix. Matrices in Pine can have dynamic numbers of rows and columns that vary across bars. The total number of elements within a matrix is the *product* of the number of rows and columns it contains (e.g., a five-row, five-column matrix contains 25 elements). Similar to [arrays](https://www.tradingview.com/pine-script-docs/language/arrays/), the total number of elements in a matrix cannot exceed 100,000.

## [Declaring a matrix](https://www.tradingview.com/#declaring-a-matrix)

Pine Script uses the following syntax for matrix declarations:

Where `<type>` is a *type template* that defines the type of elements that the matrix can contain, and `<expression>` is an expression that returns either the *reference (ID)* of a matrix or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). See the [Collections](https://www.tradingview.com/pine-script-docs/language/type-system/#collections) section of the [Type system](https://www.tradingview.com/pine-script-docs/language/type-system/) page to learn about type templates.

When initializing a matrix variable using [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), programmers must prefix the variable declaration with the [matrix](https://www.tradingview.com/pine-script-reference/v6/#type_matrix) keyword followed by a type template to explicitly define the variable’s *type identifier* (e.g., `matrix<int>` for a variable that can reference a matrix of “int” values).

The following line of code declares a `myMatrix` variable with an initial reference of [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). It uses `matrix<float>` as the type identifier, telling the compiler that the variable can accept the ID of a matrix containing “float” elements:

If a matrix variable is not initialized with [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), specifying a type identifier is optional, because the compiler can automatically determine the variable’s accepted type from the assigned matrix ID.

This code line declares a `myMatrix` variable to store the result of a call to `matrix.new<float>()`. The call creates a two-row, two-column “float” matrix with all initial elements set to 0, and then returns the ID of that matrix. An explicit type identifier is optional in this variable declaration, because the compiler uses the assigned ID to determine that the variable’s type is `matrix<float>`:

### [Using ​`var`​ and ​`varip`​ keywords](https://www.tradingview.com/#using-var-and-varip-keywords)

As with other variables, users can include the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) or [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) keywords to instruct a script to declare a matrix variable on only one bar instead of on every execution of the variable’s scope. A matrix variable declared with this keyword points to the same instance throughout the span of the chart unless the script explicitly assigns another matrix reference to it. This behavior allows a matrix and its elements to persist across bars.

This script declares an `m` variable to reference a matrix that holds a single row of two [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) elements using the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword. On every 20th bar, the script adds 1 to the first element on the first row of the `m` matrix. The [plot()](https://www.tradingview.com/pine-script-reference/v6/#fun_plot) call displays this element’s value on the chart. As we see from the plot, the value of the [matrix.get()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.get) method call persists across bars, never returning to the initial value of 0:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Declaring-a-matrix-Using-var-and-varip-keywords-1.DaUqe-zB_10ShDW.webp)

## [Reading and writing matrix elements](https://www.tradingview.com/#reading-and-writing-matrix-elements)

### [​`matrix.get()`​ and ​`matrix.set()`​](https://www.tradingview.com/#matrixget-and-matrixset)

To retrieve the value from a matrix at a specified `row` and `column` index, use [matrix.get()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.get). This function locates the specified matrix element and returns its value. Similarly, to overwrite a specific element’s value, use [matrix.set()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.set) to assign the element at the specified `row` and `column` to a new `value`.

The example below defines a square matrix `m` with two rows and columns and an `initial_value` of 0 for all elements on the first bar. The script adds 1 to each element’s value on different bars using [matrix.get()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.get) and [matrix.set()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.set) method calls. It updates the first row’s first value once every 11 bars, the first row’s second value once every seven bars, the second row’s first value once every five bars, and the second row’s second value once every three bars. The script plots each element’s value on the chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Reading-and-writing-matrix-elements-1.Cpd5xwu1_Z2j5Ymv.webp)

### [​`matrix.fill()`​](https://www.tradingview.com/#matrixfill)

To overwrite all matrix elements with a specific value, use [matrix.fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.fill). This function points all items in the entire matrix or within the `from_row/column` and `to_row/column` index range to the `value` specified in the call. For example, this snippet declares a 4x4 square matrix, then fills its elements with the result of a [math.random()](https://www.tradingview.com/pine-script-reference/v6/#fun_math.random) call:

Note when using [matrix.fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.fill) with matrices of *reference types* ([line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), or [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point)) or [UDTs](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types), all replaced elements will point to the same object passed in the function call.

This script declares a matrix with four rows and columns of [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) references, which it fills with a new [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) reference on the first bar. On each bar, the script sets the `x` property of the label referenced at row 0, column 0 to [bar\_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index), and the `text` property of the one referenced at row 3, column 3 to the number of labels on the chart. Although the matrix can reference 16 (4x4) labels, each element refers to the *same* label object, resulting in only one label on the chart with coordinates and displayed text that update on each bar:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Reading-and-writing-matrix-elements-2.EKhiO87r_27PkSE.webp)

## [Rows and columns](https://www.tradingview.com/#rows-and-columns)

### [Retrieving](https://www.tradingview.com/#retrieving)

Scripts can retrieve all the data from a specific row or column in a matrix via the [matrix.row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.row) and [matrix.col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.col) functions. These functions return the row or column contents as an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) sized according to the other dimension of the matrix. The size of a [matrix.row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.row) array equals the number of columns ([matrix.columns()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.columns)), and the size of a [matrix.col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.col) array equals the number of rows [matrix.rows()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.rows).

The script below populates a 3x2 `m` matrix with the values 1 - 6 on the first chart bar. It uses [matrix.row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.row) and [matrix.col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.col) method calls to access the first row and column arrays from the matrix and displays them on the chart in a label along with the array sizes:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Rows-and-columns-Retrieving-1.BTrlXXxp_Zjj8GI.webp)

Note that:

-   To get the sizes of the arrays displayed in the label, we used the [matrix.rows()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.rows) and [matrix.columns()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.columns) methods rather than [array.size()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.size) to demonstrate that the size of the `row0` array equals the number of matrix columns and the size of the `column0` array equals the number of matrix rows.

The [matrix.row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.row) and [matrix.col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.col) functions copy the contents of a row/column to a new [array](https://www.tradingview.com/pine-script-reference/v6/#type_array). Modifications to the [arrays](https://www.tradingview.com/pine-script-docs/language/arrays/) returned by these functions do not directly affect the elements or the shape of a matrix.

Here, we’ve modified the previous script to set the first element of `row0` to 10 via the [array.set()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.set) method before displaying the label. This script also plots the value from row 0, column 0. As we see, the label shows that the first element of the `row0` array is 10. However, the plot shows that the corresponding matrix element still has a value of 1:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Rows-and-columns-Retrieving-2.CJgBcT5Y_1sKqb7.webp)

Although changes to an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) constructed from [matrix.row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.row) or [matrix.col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.col) do not directly affect a parent matrix, it’s important to note the resulting array from a matrix containing [UDTs](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) or special types, including [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), or [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point), behaves as a *shallow copy* of a row/column, i.e., the elements within an array returned from these functions reference the same objects as the corresponding matrix elements.

This script contains a custom `myUDT` type containing a `value` field with an initial value of 0. It declares a 1x1 `m` matrix to hold a single `myUDT` instance on the first bar, then calls `m.row(0)` to copy the first row of the matrix as an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array). On every chart bar, the script adds 1 to the `value` field of the first `row` array element. In this case, the `value` field of the matrix element increases on every bar as well, because both elements refer to the same object:

### [Inserting](https://www.tradingview.com/#inserting)

Scripts can add new rows and columns to a matrix via [matrix.add\_row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.add_row) and [matrix.add\_col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.add_col). These functions insert the values or references from an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) into a matrix at the specified `row/column` index. If the `id` matrix is empty (has no rows or columns), the array referenced by `array_id` in the call can be of any size. If a row/column exists at the specified index, the matrix increases the index value for the existing row/column and all after it by one.

The script below declares an empty `m` matrix and inserts rows and columns by calling [matrix.add\_row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.add_row) and [matrix.add\_col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.add_col) as methods. It first inserts an array with three elements at row 0, turning `m` into a 1x3 matrix, then another at row 1, changing the shape to 2x3. After that, the script inserts another array at row 0, which changes the shape of `m` to 3x3 and shifts the index of all rows previously at index 0 and higher. It inserts another array at the last column index, changing the shape to 3x4. Finally, it adds an array with four values at the end row index.

The resulting matrix has four rows and columns and contains values 1-16 in ascending order. The script displays the rows of the matrix after each row/column insertion with a user-defined `debugLabel()` function to visualize the process:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Rows-and-columns-Inserting-1.SBCXGGVm_ZyieEL.webp)

### [Removing](https://www.tradingview.com/#removing)

To remove a specific row or column from a matrix, use [matrix.remove\_row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.remove_row) and [matrix.remove\_col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.remove_col). These functions remove the specified row/column and decrease the index values of all rows/columns after it by one.

For this example, we’ve added these lines of code to our “Rows and columns demo” script from the [Inserting](https://www.tradingview.com/pine-script-docs/language/matrices/#inserting) section above:

This code removes the first row and the last column of the `m` matrix using [matrix.remove\_row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.remove_row) and [matrix.remove\_col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.remove_col) method calls, then displays the rows in a label at `bar_index + 30`. As we can see, the matrix has a 3x3 shape after the script executes this block, and the index values for all existing rows are reduced by 1:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Rows-and-columns-Removing-1.Bi1zJWmd_ZpgTSa.webp)

### [Swapping](https://www.tradingview.com/#swapping)

To swap the rows and columns of a matrix without altering its dimensions, use [matrix.swap\_rows()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.swap_rows) and [matrix.swap\_columns()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.swap_columns). These functions swap the positions of the elements at the `row1/column1` and `row2/column2` indices.

Let’s add another set of code lines to the example from the [removing](https://www.tradingview.com/pine-script-docs/language/matrices/#removing) section. The following lines swap the first and last rows of the `m` matrix and display the changes in a label at `bar_index + 40`:

In the new label, we see the matrix has the same number of rows as before, and the first and last rows have traded places:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Rows-and-columns-Swapping-1.CEKWu0X8_ZXVDWE.webp)

### [Replacing](https://www.tradingview.com/#replacing)

It may be desirable in some cases to completely *replace* a row or column in a matrix. To do so, [insert](https://www.tradingview.com/pine-script-docs/language/matrices/#inserting) another array’s elements at the desired `row/column` and [remove](https://www.tradingview.com/pine-script-docs/language/matrices/#removing) the old elements previously at that index.

In the following code, we’ve defined a `replaceRow()` method that uses the [matrix.add\_row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.add_row) function to insert the new `values` at the `row` index, and the [matrix.remove\_row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.remove_row) method to remove the old row that moved to the `row + 1` index. This script uses the `replaceRow()` method to fill the rows of a 3x3 matrix with the numbers 1-9. It draws a label on the chart before and after replacing the rows using the custom `debugLabel()` method:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Rows-and-columns-Replacing-1.DOIpvAMN_ZBuSGC.webp)

## [Looping through a matrix](https://www.tradingview.com/#looping-through-a-matrix)

### [​`for`​](https://www.tradingview.com/#for)

When a script only needs to iterate over the row/column indices in a matrix, the most common method is to use [for](https://www.tradingview.com/pine-script-reference/v6/#kw_for) loops. For example, this line creates a loop with a `row` value that starts at 0 and increases by one until it reaches one less than the number of rows in the `m` matrix (i.e., the last row index):

To iterate over all index values in the `m` matrix, we can create a *nested* loop that iterates over each `column` index on each `row` value:

Let’s use this nested structure to create a [method](https://www.tradingview.com/pine-script-docs/language/methods/) that visualizes matrix elements. In the script below, we’ve defined a `toTable()` method that displays the elements of a matrix within a [table](https://www.tradingview.com/pine-script-reference/v6/#type_table) object. It iterates over each `row` index and over each `column` index on every `row`. Within the loop, it converts each element to a [string](https://www.tradingview.com/pine-script-reference/v6/#type_string) to display in the corresponding table cell.

On the first bar, the script creates an empty `m` matrix, populates it with rows, and calls `m.toTable()` to display its elements:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Looping-through-a-matrix-For-1.AD9eoMUJ_ZEOwGG.webp)

### [​`for...in`​](https://www.tradingview.com/#forin)

When a script needs to iterate over and retrieve the rows of a matrix, using the [for…in](https://www.tradingview.com/pine-script-reference/v6/#op_for...in) structure is often preferred over the standard [for](https://www.tradingview.com/pine-script-reference/v6/#kw_for) loop. This structure directly references the row [arrays](https://www.tradingview.com/pine-script-docs/language/arrays/) in a matrix, making it a more convenient option for such use cases. For example, this line creates a loop that returns the reference of an array representing a row in the `m` matrix on each iteration:

The following indicator calculates the moving average of OHLC data with an input `length` and displays the values on the chart. The custom `rowWiseAvg()` method loops through the rows of a matrix using a [for…in](https://www.tradingview.com/pine-script-reference/v6/#op_for...in) structure to produce an array containing the [array.avg()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.avg) value for each `row` array.

On the first chart bar, the script creates a new `m` matrix with four rows and `length` columns, which it queues a new column of OHLC data into by calling [matrix.add\_col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.add_col) and [matrix.remove\_col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.remove_col) as methods on each subsequent bar. It uses `m.rowWiseAvg()` to calculate the array of row-wise averages, then it plots the value of each array element on the chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Looping-through-a-matrix-For-in-1.DsFiIU_K_Z1Fdgid.webp)

Note that:

-   The [for…in](https://www.tradingview.com/pine-script-reference/v6/#op_for...in) loop structure can also access the *index* value of each row. For example, `for [i, row] in m` creates a tuple containing the `i` row index and the reference of the corresponding `row` array from the `m` matrix on each loop iteration.

## [Copying a matrix](https://www.tradingview.com/#copying-a-matrix)

### [Shallow copies](https://www.tradingview.com/#shallow-copies)

Pine scripts can copy matrices via [matrix.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.copy). This function returns a *shallow copy* of a matrix that does not affect the shape of the original matrix or its contents.

For example, this script assigns a new matrix reference to the `myMatrix` variable and adds two columns. It creates a new `myCopy` matrix from that matrix by calling [matrix.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.copy) as a method, then adds a new row to the resulting copy. It displays the rows of both matrices in labels via the user-defined `debugLabel()` function:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Copying-a-matrix-Shallow-copies-1.Bwmv7fvt_Z2gUKoY.webp)

It’s important to note that the elements within shallow copies of a matrix have the same values or references as the original matrix. When matrices contain references to special types ([line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [linefill](https://www.tradingview.com/pine-script-reference/v6/#type_linefill), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), or [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point)) or [user-defined types](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types), the elements of a shallow copy reference the same objects as the original matrix.

This script declares a `myMatrix` variable with a `newLabel` as the initial value. It then copies `myMatrix` to a `myCopy` variable by calling the built-in [matrix.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.copy) function in the dot notation form `myMatrix.copy,`and plots the number of labels. As we see below, there’s only one [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) on the chart, as the element in `myCopy` references the same object as the element in `myMatrix`. Consequently, changes to the object referenced in the copied matrix affects the object referenced in the original matrix:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Copying-a-matrix-Shallow-copies-2.CimkBVuC_XKEfb.webp)

### [Deep copies](https://www.tradingview.com/#deep-copies)

One can produce a *deep copy* of a matrix (i.e., a matrix whose elements refer to copies of the objects referenced by the original matrix) by explicitly copying each element in the matrix.

Here, we’ve added a `deepCopy()` user-defined method to our previous script. The method creates a new matrix and uses nested [\`for\` loops](https://www.tradingview.com/pine-script-docs/language/matrices/#for) to assign all elements to copies of the originals. When the script calls this method instead of [matrix.copy()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.copy), we see that there are now two labels on the chart, and any changes to the label referenced by the copied matrix do not affect the one referenced by the original matrix:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Copying-a-matrix-Deep-copies-1.DxEfU-j0_1Lkpmy.webp)

### [Submatrices](https://www.tradingview.com/#submatrices)

In Pine, a *submatrix* is a [shallow copy](https://www.tradingview.com/pine-script-docs/language/matrices/#shallow-copies) of an existing matrix that only includes the rows and columns specified by the `from_row/column` and `to_row/column` parameters. In essence, it is a sliced copy of a matrix.

For example, the script below creates an `mSub` matrix from the `m` matrix via the [matrix.submatrix()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.submatrix) method, then calls our user-defined `debugLabel()` function to display the rows of both matrices in labels:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Copying-a-matrix-Submatrices-1.BTbnoi2I_Z7HBh.webp)

## [Scope and history](https://www.tradingview.com/#scope-and-history)

Matrix variables leave historical trails on each bar, allowing scripts to use the history-referencing operator [\[\]](https://www.tradingview.com/pine-script-reference/v6/#op_%5B%5D) to interact with past matrix instances previously assigned to a variable. Additionally, scripts can modify matrices assigned to global variables from within the scopes of [user-defined functions](https://www.tradingview.com/pine-script-docs/language/user-defined-functions/), [methods](https://www.tradingview.com/pine-script-docs/language/methods/#user-defined-methods), and [conditional structures](https://www.tradingview.com/pine-script-docs/language/conditional-structures/).

This script calculates the average ratios of body and wick distances relative to the bar range over `length` bars. It displays the data along with values from `length` bars ago in a table. The user-defined `addData()` function adds columns of current and historical ratios to the a matrix created in the global scope, and the `calcAvg()` function references previous matrices assigned to the `globalMatrix` variable using the [\[\]](https://www.tradingview.com/pine-script-reference/v6/#op_%5B%5D) operator to calculate a matrix of averages:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Scope-and-history-1.iA9FQFRn_Z1tlC9r.webp)

Note that:

-   The `addData()` and `calcAvg()` functions have no parameters, as they directly interact with the `globalMatrix` and `length` variables declared in the outer scope.
-   The `calcAvg()` functions calculates the averages by adding `previous` matrices using [matrix.sum()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.sum) and multiplying all elements by `1 / length` using [matrix.mult()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.mult). We discuss these and other specialized functions in the [Matrix calculations](https://www.tradingview.com/pine-script-docs/language/matrices/#matrix-calculations) section below.

## [Inspecting a matrix](https://www.tradingview.com/#inspecting-a-matrix)

The ability to inspect the shape of a matrix and patterns within its elements is crucial, as it helps reveal important information about a matrix and its compatibility with various calculations and transformations. Pine Script includes several built-ins for matrix inspection, including [matrix.is\_square()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_square), [matrix.is\_identity()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_identity), [matrix.is\_diagonal()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_diagonal), [matrix.is\_antidiagonal()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_antidiagonal), [matrix.is\_symmetric()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_symmetric), [matrix.is\_antisymmetric()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_antisymmetric), [matrix.is\_triangular()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_triangular), [matrix.is\_stochastic()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_stochastic), [matrix.is\_binary()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_binary), and [matrix.is\_zero()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_zero).

To demonstrate these features, this example contains a custom `inspect()` method that uses conditional blocks with `matrix.is_*()` functions to return information about a matrix. It displays a string representation of an `m` matrix and the description returned from `m.inspect()` in labels on the chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Inspecting-a-matrix-1.CnldBvch_25YXn4.webp)

## [Manipulating a matrix](https://www.tradingview.com/#manipulating-a-matrix)

### [Reshaping](https://www.tradingview.com/#reshaping)

The shape of a matrix can determine its compatibility with various matrix operations. In some cases, it is necessary to change the dimensions of a matrix without affecting the number of elements or the values they reference, otherwise known as *reshaping*. To reshape a matrix in Pine, use the [matrix.reshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.reshape) function.

This example demonstrates the results of multiple reshaping operations on a matrix. The initial `m` matrix has a 1x8 shape (one row and eight columns). Through successive calls to the [matrix.reshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.reshape) method, the script changes the shape of `m` to 2x4, 4x2, and 8x1. It displays each reshaped matrix in a label on the chart using the custom `debugLabel()` method:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Manipulating-a-matrix-Reshaping-1.DYGzopbC_Z2j7E98.webp)

Note that:

-   The order of elements in `m` does not change with each `m.reshape()` call.
-   When reshaping a matrix, the product of the `rows` and `columns` arguments must equal the [matrix.elements\_count()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.elements_count) value, as [matrix.reshape()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.reshape) cannot change the number of elements in a matrix.

### [Reversing](https://www.tradingview.com/#reversing)

One can reverse the order of all elements in a matrix using [matrix.reverse()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.reverse). This function moves the references of an m-by-n matrix `id` at the i-th row and j-th column to the m - 1 - i row and n - 1 - j column.

For example, this script creates a 3x3 matrix containing the values 1-9 in ascending order, then uses the [matrix.reverse()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.reverse) method to reverse its contents. It displays the original and modified versions of the matrix in labels on the chart via `m.debugLabel()`:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Manipulating-a-matrix-Reversing-1.Cgfm4aYH_1ccxk3.webp)

### [Transposing](https://www.tradingview.com/#transposing)

Transposing a matrix is a fundamental operation that flips all rows and columns in a matrix about its *main diagonal* (the diagonal vector of all values in which the row index equals the column index). This process produces a new matrix with reversed row and column dimensions, known as the *transpose*. Scripts can calculate the transpose of a matrix using [matrix.transpose()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.transpose).

For any m-row, n-column matrix, the matrix returned from [matrix.transpose()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.transpose) will have n rows and m columns. All elements in a matrix at the i-th row and j-th column correspond to the elements in its transpose at the j-th row and i-th column.

This example declares a 2x4 `m` matrix, calculates its transpose by calling [matrix.transpose()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.transpose) as a method, then displays strings representing both matrices on the chart using our custom `debugLabel()` method. As we can see below, the transposed matrix has a 4x2 shape, and the rows of the transpose match the columns of the original matrix:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Manipulating-a-matrix-Transposing-1.DLTkeyZ__ZDefeU.webp)

### [Sorting](https://www.tradingview.com/#sorting)

Scripts can sort the contents of a matrix via [matrix.sort()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.sort). Unlike [array.sort()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.sort), which sorts *elements*, this function organizes all *rows* in a matrix in a specified `order` ([order.ascending](https://www.tradingview.com/pine-script-reference/v6/#var_order.ascending) by default) based on the values in a specified `column`.

This script declares a 3x3 `m` matrix, sorts the rows of the `m1` copy in ascending order based on the first column, then sorts the rows of the `m2` copy in descending order based on the second column. It displays the original matrix and sorted copies in labels using our `debugLabel()` method:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Manipulating-a-matrix-Sorting-1.7v_kYwQL_ZOu1j2.webp)

It’s important to note that [matrix.sort()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.sort) does not sort the columns of a matrix. However, one *can* use this function to sort matrix columns with the help of [matrix.transpose()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.transpose).

As an example, this script contains a `sortColumns()` method that uses the [matrix.sort()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.sort) method to sort the [transpose](https://www.tradingview.com/pine-script-docs/language/matrices/#transposing) of a matrix using the column corresponding to the `row` of the original matrix. The script uses this method to sort the `m` matrix based on the contents of its first row:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Manipulating-a-matrix-Sorting-2.BaU7IEP__2g88Bo.webp)

### [Concatenating](https://www.tradingview.com/#concatenating)

Scripts can *concatenate* two matrices using [matrix.concat()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.concat). This function appends the rows of an `id2` matrix to the end of an `id1` matrix with the same number of columns.

To create a matrix with elements representing the *columns* of a matrix appended to another, [transpose](https://www.tradingview.com/pine-script-docs/language/matrices/#transposing) both matrices, use [matrix.concat()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.concat) on the transposed matrices, then [transpose()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.transpose) the result.

For example, this script appends the rows of the `m2` matrix to the `m1` matrix and appends their columns using *transposed copies* of the matrices. It displays the `m1` and `m2` matrices and the results after concatenating their rows and columns in labels using the custom `debugLabel()` method:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Manipulating-a-matrix-Concatenating-1.Dk8fPc4l_1FGbFm.webp)

## [Matrix calculations](https://www.tradingview.com/#matrix-calculations)

### [Element-wise calculations](https://www.tradingview.com/#element-wise-calculations)

Pine scripts can calculate the *average*, *minimum*, *maximum*, and *mode* of all elements within a matrix via [matrix.avg()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.avg), [matrix.min()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.min), [matrix.max()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.max), and [matrix.mode()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.mode). These functions operate the same as their `array.*` equivalents, allowing users to run element-wise calculations on a matrix, its [submatrices](https://www.tradingview.com/pine-script-docs/language/matrices/#submatrices), and its [rows and columns](https://www.tradingview.com/pine-script-docs/language/matrices/#rows-and-columns) using the same syntax. For example, the built-in `*.avg()` functions called on a 3x3 matrix with values 1-9 and an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) with the same nine elements will both return a value of 5.

The script below uses `*.avg()`, `*.max()`, and `*.min()` methods to calculate developing averages and extremes of OHLC data in a period. It adds a new column of [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), and [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) values to the end of the `ohlcData` matrix whenever `queueColumn` is `true`. When `false`, the script uses the [matrix.get()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.get) and [matrix.set()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.set) methods to adjust the elements in the last column for developing HLC values in the current period. It uses the `ohlcData` matrix, a submatrix, and row and column arrays to calculate the developing OHLC4 and HL2 averages over `length` periods, the maximum high and minimum low over `length` periods, and the current period’s developing OHLC4 price:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Matrix-calculations-Element-wise-calculations-1.qqvZC3jo_uJ39n.webp)

Note that:

-   In this example, we used `array.*()` and `matrix.*()` methods interchangeably to demonstrate their similarities in syntax and behavior.
-   Users can calculate the matrix equivalent of [array.sum()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.sum) by multiplying the values of [matrix.avg()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.avg) and [matrix.elements\_count()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.elements_count).

### [Special calculations](https://www.tradingview.com/#special-calculations)

Pine Script features several built-in functions for performing essential matrix arithmetic and linear algebra operations, including [matrix.sum()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.sum), [matrix.diff()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.diff), [matrix.mult()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.mult), [matrix.pow()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.pow), [matrix.det()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.det), [matrix.inv()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.inv), [matrix.pinv()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.pinv), [matrix.rank()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.rank), [matrix.trace()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.trace), [matrix.eigenvalues()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.eigenvalues), [matrix.eigenvectors()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.eigenvectors), and [matrix.kron()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.kron). These functions are advanced features that facilitate a variety of matrix calculations and transformations.

Below, we explain a few fundamental functions with some basic examples.

#### [​`matrix.sum()`​ and ​`matrix.diff()`​](https://www.tradingview.com/#matrixsum-and-matrixdiff)

Scripts can perform addition and subtraction of two matrices with the same shape or a matrix and a scalar value using the [matrix.sum()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.sum) and [matrix.diff()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.diff) functions. These functions use the values from the `id2` matrix or scalar to add to or subtract from the elements in `id1`.

This script demonstrates a simple example of matrix addition and subtraction in Pine. It creates a 3x3 matrix, calculates its [transpose](https://www.tradingview.com/pine-script-docs/language/matrices/#transposing), then calculates the [matrix.sum()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.sum) and [matrix.diff()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.diff) results using the two matrices. This example displays the original matrix, its [transpose](https://www.tradingview.com/pine-script-docs/language/matrices/#transposing), and the resulting sum and difference matrices in labels on the chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Matrix-calculations-Special-calculations-1.CqDsJl37_RrqVF.webp)

Note that:

-   In this example, we’ve labeled the original matrix as “A” and the transpose as “Aᵀ”.
-   Adding “A” and “Aᵀ” produces a *symmetric* matrix, and subtracting them produces an *antisymmetric* matrix. The functions [matrix.is\_symmetric()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_symmetric) and [matrix.is\_antisymmetric()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.is_antisymmetric) test a matrix for these conditions.

#### [​`matrix.mult()`​](https://www.tradingview.com/#matrixmult)

Scripts can multiply two matrices via the [matrix.mult()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.mult) function. This function can also multiply a matrix by an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) or a scalar value.

In the case of multiplying two matrices, unlike addition and subtraction, matrix multiplication does not require two matrices to share the same shape. However, the number of columns in the first matrix must equal the number of rows in the second one. The resulting matrix returned by [matrix.mult()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.mult) will contain the same number of rows as the `id1` matrix and the same number of columns as the `id2` matrix. For instance, a 2x3 matrix multiplied by a 3x4 matrix will produce a matrix with two rows and four columns, as shown below. Each value within the resulting matrix is the [dot product](https://en.wikipedia.org/wiki/Dot_product) of the corresponding row in the `id1` maxtrix and column in the `id2` matrix:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Matrix-calculations-Special-calculations-2.B9VMtj33_ZXAisD.webp)

Note that:

-   In contrast to the multiplication of scalars, matrix multiplication is *non-commutative*, i.e., `matrix.mult(a, b)` does not necessarily produce the same result as `matrix.mult(b, a)`. In the context of our example, the latter will raise a runtime error because the number of columns in `b` doesn’t equal the number of rows in `a`.

When multiplying a matrix and an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array), this function treats the operation the same as multiplying the `id1` matrix by a single-column matrix, but it returns an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) with the same number of elements as the number of matrix rows. When [matrix.mult()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.mult) passes a scalar as its `id2` value, the function returns a new matrix whose elements are the elements in the `id1` matrix multiplied by the `id2` value.

#### [​`matrix.det()`​](https://www.tradingview.com/#matrixdet)

A *determinant* is a scalar value associated with a square matrix that describes some of its characteristics, namely its invertibility. If a matrix has an [inverse](https://www.tradingview.com/pine-script-docs/language/matrices/#matrixinv-and-matrixpinv), its determinant is nonzero. Otherwise, the matrix is *singular* (non-invertible). Scripts can calculate the determinant of a matrix via [matrix.det()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.det).

Programmers can use determinants to detect similarities between matrices, identify *full-rank* and *rank-deficient* matrices, and solve systems of linear equations, among other applications.

For example, this script uses determinants to solve a system of linear equations with a matching number of unknown values using [Cramer’s rule](https://en.wikipedia.org/wiki/Cramer's_rule). The user-defined `solve()` function returns the reference of an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array) containing solutions for each unknown value in the system, where the n-th element of the array is the determinant of the coefficient matrix with the n-th column replaced by the column of constants divided by the determinant of the original coefficients.

In this script, we’ve defined the matrix `m` that holds coefficients and constants for these three equations:

The solution to this system is `(x0 = 1, x1 = 2, x2 = 3)`. The script calculates these values from `m` via `m.solve()` and plots them on the chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Matrix-calculations-Special-calculations-3.Bq84ZoEi_1X2sQR.webp)

Note that:

-   Solving systems of equations is particularly useful for *regression analysis*, e.g., linear and polynomial regression.
-   Cramer’s rule works fine for small systems of equations. However, it’s computationally inefficient on larger systems. Other methods, such as [Gaussian elimination](https://en.wikipedia.org/wiki/Gaussian_elimination), are often preferred for such use cases.

#### [​`matrix.inv()`​ and ​`matrix.pinv()`​](https://www.tradingview.com/#matrixinv-and-matrixpinv)

For any non-singular square matrix, there is an inverse matrix that yields the identity matrix when [multiplied](https://www.tradingview.com/pine-script-docs/language/matrices/#matrixmult) by the original. Inverses have use in various matrix transformations and solving systems of equations. Scripts can calculate the inverse of a matrix **when one exists** via the [matrix.inv()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.inv) function.

For singular (non-invertible) matrices, one can calculate a generalized inverse ([pseudoinverse](https://en.wikipedia.org/wiki/Moore%E2%80%93Penrose_inverse)), regardless of whether the matrix is square or has a nonzero [determinant](https://www.tradingview.com/pine-script-docs/language/matrices/#matrixdet), via the [matrix.pinv()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.pinv) function. Keep in mind that unlike a true inverse, the product of a pseudoinverse and the original matrix does not necessarily equal the identity matrix unless the original matrix *is invertible*.

The following example forms a 2x2 `m` matrix from user inputs, then calls [matrix.inv()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.inv) and [matrix.pinv()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.pinv) as methods to calculate the inverse or pseudoinverse of `m`. The script displays [strings](https://www.tradingview.com/pine-script-docs/concepts/strings/) representing the original matrix, its inverse or pseudoinverse, and their product in labels on the chart:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Matrix-calculations-Special-calculations-4.BXfICGI-_Z1Y52Ud.webp)

Note that:

-   This script calls `m.inv()` only when `isInvertible` is `true`, i.e., when `m` is square and has a nonzero [determinant](https://www.tradingview.com/pine-script-docs/language/matrices/#matrixdet). Otherwise, it uses `m.pinv()` to calculate the generalized inverse.

#### [​`matrix.rank()`​](https://www.tradingview.com/#matrixrank)

The *rank* of a matrix represents the number of linearly independent vectors (rows or columns) it contains. In essence, matrix rank measures the number of vectors one cannot express as a linear combination of others, or in other words, the number of vectors that contain **unique** information. Scripts can calculate the rank of a matrix via [matrix.rank()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.rank).

This script identifies the number of linearly independent vectors in two 3x3 matrices (`m1` and `m2`) using [matrix.rank()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.rank) and plots the values in a separate pane. As we see on the chart, the `m1.rank()` value is 3 because each vector is unique. The `m2.rank()` value, on the other hand, is 1 because it has just one unique vector:

![image](https://www.tradingview.com/pine-script-docs/_astro/Matrices-Matrix-calculations-Special-calculations-5.DU77KrgW_Z14e0aC.webp)

Note that:

-   The highest rank value a matrix can have is the minimum of its number of rows and columns. A matrix with the maximum possible rank is known as a *full-rank* matrix, and any matrix without full rank is known as a *rank-deficient* matrix.
-   The [determinants](https://www.tradingview.com/pine-script-docs/language/matrices/#matrixdet) of full-rank square matrices are nonzero, and such matrices have [inverses](https://www.tradingview.com/pine-script-docs/language/matrices/#matrixinv-and-matrixpinv). Conversely, the determinant of a rank-deficient matrix is always 0.
-   For any matrix that contains nothing but the same value in each of its elements (e.g., a matrix filled with 0), the rank is always 0 since none of the vectors hold unique information. For any other matrix with distinct values, the minimum possible rank is 1.

## [Error handling](https://www.tradingview.com/#error-handling)

In addition to usual **compiler** errors, which occur during a script’s compilation due to improper syntax, scripts using matrices can raise specific **runtime** errors during their execution. When a script raises a runtime error, it displays a red exclamation point next to the script title. Users can view the error message by clicking this icon.

In this section, we discuss runtime errors that users may encounter while utilizing matrices in their scripts.

### [The row/column index (xx) is out of bounds, row/column size is (yy).](https://www.tradingview.com/#the-rowcolumn-index-xx-is-out-of-bounds-rowcolumn-size-is-yy)

This runtime error occurs when trying to access indices outside the matrix dimensions with functions including [matrix.get()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.get), [matrix.set()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.set), [matrix.fill()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.fill), and [matrix.submatrix()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.submatrix), as well as some of the functions relating to the [rows and columns](https://www.tradingview.com/pine-script-docs/language/matrices/#rows-and-columns) of a matrix.

For example, this code contains two lines that will produce this runtime error. The `m.set()` method references a `row` index that doesn’t exist (2). The `m.submatrix()` method references all column indices up to `to_column - 1`. A `to_column` value of 4 results in a runtime error because the last column index referenced (3) does not exist in `m`:

Users can avoid this error in their scripts by ensuring their function calls do not reference indices greater than or equal to the number of rows/columns.

### [The array size does not match the number of rows or columns in the matrix.](https://www.tradingview.com/#the-array-size-does-not-match-the-number-of-rows-or-columns-in-the-matrix)

When using [matrix.add\_row()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.add_row) and [matrix.add\_col()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.add_col) functions to [insert](https://www.tradingview.com/pine-script-docs/language/matrices/#inserting) rows and columns into a non-empty matrix, the size of the inserted array must align with the matrix dimensions. The size of an inserted row must match the number of columns, and the size of an inserted column must match the number of rows. Otherwise, the script will raise this runtime error. For example:

Note that:

-   When `m` is empty, one can insert a row or column array of *any* size, as shown in the first `m.add_col()` line.

### [Cannot call matrix methods when the ID of matrix is ‘na’.](https://www.tradingview.com/#cannot-call-matrix-methods-when-the-id-of-matrix-is-na)

When a matrix variable is assigned to `na`, it means that the variable doesn’t reference an existing object. Consequently, one cannot use built-in `matrix.*()` functions and methods with it. For example:

To resolve this error, assign `m` to a valid matrix instance before using `matrix.*()` functions.

### [Matrix is too large. Maximum size of the matrix is 100,000 elements.](https://www.tradingview.com/#matrix-is-too-large-maximum-size-of-the-matrix-is-100000-elements)

The total number of elements in a matrix ([matrix.elements\_count()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.elements_count)) cannot exceed **100,000**, regardless of its shape. For example, this script will raise an error because it [inserts](https://www.tradingview.com/pine-script-docs/language/matrices/#inserting) 1000 rows with 101 elements into the `m` matrix:

### [The row/column index must be 0 <= from\_row/column < to\_row/column.](https://www.tradingview.com/#the-rowcolumn-index-must-be-0--from_rowcolumn--to_rowcolumn)

When using `matrix.*()` functions with `from_row/column` and `to_row/column` indices, the `from_*` values must be less than the corresponding `to_*` values, with the minimum possible value being 0. Otherwise, the script will raise a runtime error.

For example, this script shows an attempt to declare a [submatrix](https://www.tradingview.com/pine-script-docs/language/matrices/#submatrices) from a 4x4 `m` matrix with a `from_row` value of 2 and a `to_row` value of 2, which will result in an error:

### [Matrices ‘id1’ and ‘id2’ must have an equal number of rows and columns to be added.](https://www.tradingview.com/#matrices-id1-and-id2-must-have-an-equal-number-of-rows-and-columns-to-be-added)

When using [matrix.sum() and matrix.diff()](https://www.tradingview.com/pine-script-docs/language/matrices/#matrixsum-and-matrixdiff) functions, the `id1` and `id2` matrices must have the same number of rows and the same number of columns. Attempting to add or subtract two matrices with mismatched dimensions will raise an error, as demonstrated by this code:

### [The number of columns in the ‘id1’ matrix must equal the number of rows in the matrix (or the number of elements in the array) ‘id2’.](https://www.tradingview.com/#the-number-of-columns-in-the-id1-matrix-must-equal-the-number-of-rows-in-the-matrix-or-the-number-of-elements-in-the-array-id2)

When using [matrix.mult()](https://www.tradingview.com/pine-script-docs/language/matrices/#matrixmult) to multiply an `id1` matrix by an `id2` matrix or array, the [matrix.rows()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.rows) or [array.size()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.size) of `id2` must equal the [matrix.columns()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.columns) in `id1`. If they don’t align, the script will raise this error.

For example, this script tries to multiply two 2x3 matrices. While *adding* these matrices is possible, *multiplying* them is not:

### [Operation not available for non-square matrices.](https://www.tradingview.com/#operation-not-available-for-non-square-matrices)

Some matrix operations, including [matrix.inv()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.inv), [matrix.det()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.det), [matrix.eigenvalues()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.eigenvalues), and [matrix.eigenvectors()](https://www.tradingview.com/pine-script-reference/v6/#fun_matrix.eigenvectors) only work with **square** matrices, i.e., matrices with the same number of rows and columns. When attempting to execute such functions on non-square matrices, the script will raise an error stating the operation isn’t available or that it cannot calculate the result for the matrix `id`. For example:
