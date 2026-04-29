## Functional Attribute Dialog {#t131009 .heading2}

The **Functional Attribute** dialog (or **Expression** dialog) opens
from the [Functional
Attributes](functional_attributes_dialog_box.htm "Functional Attributes Dialog Box"){#h131010
.jumptemplate target="_self"} dialog. You can create and edit the name
and expression for a functional attribute. This dialog functions as a
calculator that you can use to provide calculated information for
queries. This calculator provides a simple Excel-like interface with
standard operators plus syntax information. You can also open this
dialog from the
[Aggregation](aggregating_features.htm "Aggregating Features"){#h131014
.jumptemplate target="_self"} and [Analytical
Merge](merging_feature_classes_and_queries.htm "Merging Feature Classes and Queries"){#h131016
.jumptemplate target="_self"} commands, and for GeoMedia Professional
and GeoMedia Advantage, from the [Update
Attributes](updating_attributes.htm "Updating Attributes in GeoMedia Professional and GeoMedia Advantage"){#h131026
.jumptemplate target="_self"} command.

This dialog supports aliases for attribute names. Aliases are
user-friendly names defined by you that do not follow the standard
GeoMedia naming conventions and can contain special characters and
spaces. You can define such aliases using the **Rename Attribute**
dialog within **Categories** command, **Attribute Selection** command,
and elsewhere. If an alias is present for an attribute, the alias name
is presented rather than the original attribute name. When the selected
attribute has an alias and is placed in the expression box, it is
enclosed within a unique special character combination (alias
delimiters). This is required to distinguish aliases from the original
attribute names, so that they can be replaced with the original
attribute names for filtering. You can also enter an expression that
uses alias names instead of original names, but the alias names must be
enclosed within the alias delimiters. For example, if the original
attribute name is "STATE_NAME" and the alias name is "State Name", the
expression "STATE_NAME = 'Alabama'" must be entered as "{#State Name#} =
'Alabama'".

For more information on functional attribute expressions, see
[Expression Function
Packages](ExpressionFunctionPackagesNew.htm "Expression Function Packages"){#h209259
.jumptemplate target="_self"}.

### Dialog Options {#dialog-options .heading3}

**Functional attribute name -** Enter or edit the attribute name.

**Output type -** Displays the output data type produced by the
expression (point, line, area, text, long integer, and so forth) and,
therefore, the data type of the functional attribute. This is a
read-only field.

**Format -** Review or edit the format of the output functional
attributes when the output type is Boolean, Byte, Integer, Long Integer,
Single, Double, Currency, Date, Text, or Memo. The default value depends
on the output data type.

**Precision** - Review or edit the display precision of the output
functional attributes when the format is Fixed, Standard, or Currency
and the output type is Single, Double, or Currency. The default value is
2.

**Length** - Review or edit the length of the output functional
attribute for text. This field is enabled only for the Text output
type. Default length is 255. You can specify any value from 1 - 255.

**Expression** - Displays the expression that will be calculated as the
functional attribute. When the field is read-write, you may enter or
edit the expression.

**Add** - Create a new functional attribute as defined on the dialog.

**OK** - Update the attribute with your changes when editing the
properties of an existing functional attribute.

**Close -** Discard the functional attribute currently defined on the
dialog and dismiss the dialog.

**Cancel** - Discard your changes and dismiss the dialog when editing
the properties of an existing functional attribute.

**Undo** - Undo any changes or additions to an expression.

**Paste** - Paste a selected function or attribute into the expression
field. This operation does not involve the clipboard and is not to be
confused with the traditional Windows paste operation.

**Operators** - Select an operator to specify an action to be performed
on one or more operands. The following operators are available:  **+, -,
\*, /, =, \<\>, \<, \<=, \>, \>=, AND, OR, NOT, XOR, LIKE, BETWEEN, IN,
IS, %, &, \^,** and **\~**.

**Categories** - Select a category from the list of all registered
categories. There are at least the following selections: **All
Functions**, **Most Commonly Used Functions**, **Operators**, and
**Constants**.

**Functions** - Select a function from the list of all functions
belonging to the selected function category. If the **All Functions**
category is selected, all available functions are displayed.

**Attributes** - Select an attribute to be used as input parameters for
functions.

**Syntax** - Displays the syntax definition for the selected function
and a tooltip that provides a brief description of the selected
function.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can select this syntax
statement and paste it elsewhere.
