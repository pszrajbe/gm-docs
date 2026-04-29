#### Add/Modify Multi-Value Filter Dialog Box {#t341795 .heading4}

The **Add Multi-Value Filter** dialog box displays when you select
**Toolbox \> Attribute Validation \> Attribute Rules**, enter a new rule
name, select a feature class name, and click **Multi-Value Filter**.
 The **Modify Multi-Value Filter** dialog box displays when you double
click an existing multi-value filter on the **Manage Attribute
Validation Rules** dialog box.

### Dialog Box Options {#dialog-box-options .heading3}

**Feature Class Name**

Displays the **Feature Class Name** that was entered in the **Rules**
grid on the **Manage Attribute Validation Rules** dialog box.

**Attribute name**

Select the attribute the filter applies to.

**Multi-value delimiter**

Specify the character used to separate attribute values.  For example,
if an attribute has values of X1,X2,X3, enter a comma as the delimiter.
 The delimiter must be surrounded by brackets.  Example:

`<,>`{.monospacebold}

**Multi-value filter grid**

This grid allows you to enter values that are contained within an
attribute string to be verified against the string.

**Operator**

Select one of two operators:  = or LIKE.

**Attribute Value**

Enter an attribute value.

**Attribute Filter**

Displays a defined attribute filter.  If you double click this field,
the **Attribute Filter** dialog box displays.

**Rule Order Buttons**

The following buttons allow you to reorder the rules.  The order of the
rules determines the sequence in which the lines in the rule are
executed.

![](o342435.png){#f342435 .hgdalloutputslinkedgeomediatemplate
height="22" width="24" vspace="0" hspace="0" align="bottom" border="0"}
**Move First**

Click to move the selected rule to the top row.

![](o342436.png){#f342436 .hgdalloutputslinkedgeomediatemplate
height="22" width="24" vspace="0" hspace="0" align="bottom" border="0"}
**Move Up**

Click to move the selected rule up one row.

![](o342437.png){#f342437 .hgdalloutputslinkedgeomediatemplate
height="22" width="24" vspace="0" hspace="0" align="bottom" border="0"}
**Move Down**

Click to move the selected rule down one row.

![](o342438.png){#f342438 .hgdalloutputslinkedgeomediatemplate
height="22" width="24" vspace="0" hspace="0" align="bottom" border="0"}
**Move Last**

Click to move the selected rule to the bottom row.

**Enforce value order**

Select this check box if you want to require the attribute values to be
in the order defined by the order of the rows in the **Multi-value
filter** list.

**Remove**

This button is available when a row in the **Multi-value filter** grid
is selected.  Click to remove the selected rule from the **Multi-value
filter** grid.

**Attribute Filter**

This button is available when a row in the **Multi-value filter** grid
is selected.  Click to display the **Attribute Filter** dialog box,
where you can add a new attribute filter or modify an existing filter.
