#### Calculator - Using {#t367061 .heading4}

The **Calculator** is used to create a new grid layer by applying
mathematical and/or relational function(s) to one or more grid layers.
When **Calculator** expressions include more than one grid layer, those
layers must have a minimum of one cell that is spatially coincident.

### Overview {#overview .heading3}

When the **Calculator** is first opened, it is in **Standard** view.

![](o367460.png){#f367460 .hgdalloutputslinkedgeomediatemplate
height="416" width="325" vspace="0" hspace="0" align="bottom"
border="0"}

This view is compact and is used for basic arithmetic operations. To
change to **Scientific** view, select **Scientific**. The **Scientific**
view (shown below, with annotations) is for more advanced functions

![](o367461.png){#f367461 .hgdalloutputslinkedgeomediatemplate
height="378" width="458" vspace="0" hspace="0" align="bottom"
border="0"}

### Expression Builder Window {#expression-builder-window .heading3}

The **Expression Builder window** is in the top portion of the
**Calculator**. Expressions are constructed in this space using the
keypad(s), and the **Available Layers** list. An expression must include
at least one grid layer name. To add a layer name to an expression,
double click the name in the **Available Layer** list. Layer names
always appear in expressions enclosed by quotes:

`"GridLayerName"`{.monospace}

When a **Calculator** operation is to be applied to the values of a
layer attribute, double click the layer name then choose the attribute
from the drop-down list. The layer name and attribute will be connected
by a period and the attribute name will be enclosed by square brackets:

`"GridLayerName.[AttributeName]"`{.monospace}

To add a numeric value or an operation or function to an expression,
click the necessary key on the keypad. Functions that take a value or
grid layer as an argument enclose the value or grid layer name in
parentheses:

`count("GridLayerName")`{.monospace}

When a function that takes an argument is added to the expression, the
insertion point is automatically placed between the parentheses, so the
order in which to build such an expression is:

- click the function key
- double-click the layer name.

Expressions can also be built and/or edited using the mouse and
keyboard. Clicking in the **Expression Builder window** sets the
insertion point. Text in the **Expression Builder window** can be
selected, copied or cut, and pasted elsewhere. The Clipboard functions
are accessed by command keys (CTRL+X for Cut, CTRL+C for Copy, CTRL+V
for Paste) or by a context (right-click) menu.

To remove all text from the **Expression Builder** window, click
**Clear** ![](o367462.png){#f367462 .hgdalloutputslinkedgeomediatemplate
height="22" width="65" vspace="0" hspace="0" align="bottom" border="0"}.

### Available Layers List {#available-layers-list .heading3}

The **Layers list** displays the names of all grid layers in the current
Study Area. Double-click on a layer name to insert the layer name at the
insertion point in the **Expression Builder window**. Quotes will be
automatically placed around the name, in accordance with **Calculator**
syntax. When appropriate, choose the layer attribute from the
**Attributes** drop-down list. If an attribute is added to the
expression, it will be joined to the layer name by a period, and the
attribute name will be enclosed in square brackets.

### Numeric Keypad {#numeric-keypad .heading3}

Click on the numbers in the keypad to enter values into the **Expression
Builder** window at the insertion point. The **List Separator** and
**Decimal** buttons reflect the current locale of the system. For
example, the "," and "." buttons found on an English system will appear
as ";" and "," on a German system.

### Function Keypad {#function-keypad .heading3}

The functions keypad is displayed only when the **Calculator** is in
**Scientific view**. Click on a function key to place the function name
or symbol in the **Expression Builder window** at the insertion point.
Functions that take a value or grid layer as an argument (such as, for
example, the trigonometric functions) must have parentheses enclosing
the argument. When such a function is added to an expression, it will
include the parentheses, and the insertion point will be automatically
placed between the parentheses.

### Evaluating an Expression {#evaluating-an-expression .heading3}

Once an expression has been completed in the **Expression Builder
window**, clicking **OK** applies the expression to the specified grid
layers, and produces the **Result layer**.
