#### Attributes Tab (Add/Edit Feature Class Definitions Dialog Box) {#t341862 .heading4}

This tab displays when you click **Attributes** on the **Add/Edit
Feature Class Definitions** dialog box.

Use this tab to add, edit, or remove the non-graphic attributes for the
selected feature class.

### Tab Options {#tab-options .heading3}

**Field Definitions**

This grid lets you define the fields for the feature class attributes.

**Key**

Optional.  If checked, indicates that the field is a primary field.

**Name**

The name of the attribute.

**Type**

The data type of the attribute. The following data types are available:
 text, memo, autonumber, byte, integer, long, single, double, currency,
boolean, and date.

**PickList**

If checked, indicates that a picklist has been set for the attribute.

**Description**

(Optional)  The description of the feature class.

**Displayable**

If checked, indicates that the attribute is displayable.

**Add to Global**

Displays the global named group the attribute belongs to, if it is a
global attribute.  If the cell is empty, you can add this attribute to
the global attribute list by selecting the button at the end of the
cell, which displays the **[Add to
Globals](sm_add_to_globals_dialog_box.htm "Add to Globals Dialog Box"){#h342241
.jumptemplate target="_self"}** dialog box.

**Format**

Contains the available numeric formats if you selected a numeric data
type.  The numeric formats include:

- General number (3456.789)
- Fixed (3456.79)
- Standard (3,456.79)
- Percent (123.00%)
- Currency (\$3,245.789)

This field is titled **Length** if you select a text data type.

If you select the data type of **Date**, the field will contain a
drop-down list with the values:

- Date
- Time
- Date/Time

If you select the data type of **Boolean**, the field name is changed to
**Wording** and the drop-down list contains the values:

- True/False
- Yes/No
- On/Off

A **Custom** button will display next to the **Wording** field in order
for you to provide the custom wording for a Boolean type.  Clicking this
button displays a **[Custom
Boolean](sm_custom_boolean_dialog_box.htm "Custom Boolean Dialog Box"){#h342239
.jumptemplate target="_self"}** dialog box that allows you to define
customized affirmative and negative values.

**Default value**

The default value for the attribute when new records are created.

**Decimal places**

The precision for the selected numeric data type.  This field changes to
a checkbox labeled **Hypertext** if you select a text data type.

**Remove**

Removes the selected attributes from the attributes grid with a
confirmation box.

**Set PickList\...**

This button is enabled when you select a single attribute, and displays
the [Set
PickList](sm_set_picklist_dialog_box.htm "Set PickList Dialog Box"){#h342240
.jumptemplate target="_self"} dialog box that lets you define the pick
list for the selected attribute.
