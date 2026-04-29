## Functional Attributes Right-Click Menu {#t131021 .heading2}

The **Functional Attributes** right-click mouse menu is accessed from
the
[Aggregation](aggregation_dialog_box.htm "Aggregation Dialog Box"){#h131022
.jumptemplate target="_self"} and [Analytical
Merge](analytical_merge_dialog_box.htm "Analytical Merge Dialog Box"){#h131018
.jumptemplate target="_self"} dialog boxes as an alternative to using
the dialog box interface.  This menu contains shortcuts for creating
common functional attribute definitions.  The menu items for **New**,
**Properties**, and **Delete** perform the same function as the buttons
on the dialog box.

### Menu Options {#menu-options .heading3}

**New**

Select to open a submenu with the following items:

**Custom**

Opens the **[Functional
Attribute](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008
.jumptemplate target="_self"}** dialog box for creating new functional
attributes.

**Count(\*)**

Adds a new functional attribute with a default name of
\"CountOf\<Feature\>\" where \<Feature\> is the name of the feature
class or query input to the command.  The expression for the functional
attribute is "COUNT(\*)".

**\[Function\] \> \[Attribute\]**

Adds a new functional attribute with a default name of
"\<Function\>Of\<Attribute\>", where \<Function\> is the name of the
function (**AVERAGE**, **COUNT**, **FIRST**, **MAX**, **MEDIAN**,
**MIN**, **SUM**), and \<Attribute\> is the name of the attribute
chosen.  For example, to obtain the sum of the "Population" attribute,
the default functional attribute name would be "SumOfPopulation".  The
expression for the functional attribute is
"\<Function\>(\<Attribute\>)", for example, "SUM(Population)".

**\[Function\] \> Multiple Attributes**

Opens the **[Multiple
Attributes](multiple_attributes_dialog_box.htm "Multiple Attributes Dialog Box"){#h131024
.jumptemplate target="_self"}** dialog box for creating multiple new
functional attributes as in the previous bulleted item, one per chosen
attribute from the list of all attributes from the input feature class
or query that are of a data type valid for the selected function.  After
checking appropriate attributes, clicking **OK** dismisses the dialog
box and returns one new output functional attribute for each attribute
chosen.

**Properties**

Opens the **Functional Attribute** dialog box for reviewing or editing
functional attributes.

**Delete**

Deletes selected functional attributes.
