### Calculator {#t367063 .heading3}

On the **Grid** tab, in the **Analysis** panel, click **Calculator.**

The **Calculator** creates a new grid layer by applying mathematical
and/or relational operations to one or more input grid layers. The
operations are applied to the values of the cells of the input grid
layer(s) in a process known as \"layer math\" or \"overlay math.\"

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The list separator is locale
specific.  For example, the MAX function on a German system would be
written as \"MAX(x1; x2; ...)\".

### Examples {#examples .heading3}

The following simple examples illustrate some **Calculator** functions.

**Unit conversion** -- The following expression converts data values
from feet to meters:

`"DEM_in_Feet" * 0.3048`{.monospace}

A new grid layer is created, with the same coordinate system, extents,
and cell resolution as the input layer, and with each cell value equal
to the product of the corresponding input cell value and the conversion
factor 0.3048.

**Evaluate change** -- The following expression produces a layer
measuring change in population over time:

`"Population_1980" - "Population_1970"`{.monospace}

A new grid layer is created, with cell values equal to the difference of
the corresponding cell values of the input layers. As with any layer
resulting from a **Calculator** operation on two or more layers, the
result layer has the same coordinate system and cell resolution as the
input layers, and extents equal to the intersection of the input layers
(that is, their \"overlap,\" which could be as little as a single cell,
or as much as the entire layer).

**Convert data type** -- The following expression creates a result layer
of floating point values:

`float("Fixed_Point_Layer")`{.monospace}

And the following expression creates a result layer of fixed point
values:

`trunc("Floating_Point_Layer")`{.monospace}

(The integer values resulting from the \"trunc\" function are truncated,
rather than rounded.)

### More Information {#more-information .heading3}

- [Using the Calculator](calc-using.htm "Calculator - Using"){#h367463
  .jumptemplate target="_self"}
- [Operators supported in the
  Calculator](calc-operations.htm "Calculator Operators"){#h367464
  .jumptemplate target="_self"}
- [Order of
  operations](calc-orderofops.htm "Calculator - Order of Operations"){#h367465
  .jumptemplate target="_self"}
- [VOID data in
  expressions](calc-voiddata.htm "Calculator - VOID in Algebraic Expressions"){#h367466
  .jumptemplate target="_self"}
