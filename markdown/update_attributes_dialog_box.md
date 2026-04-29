## Update Attributes Dialog Box {#t131029 .heading2}

Select **Vector \> Attributes \> Update \> Update Attributes** (GeoMedia
Professional and GeoMedia Advantage) to open the **Update Attributes**
dialog box. Use this dialog box to change the attribute values for one
or more features automatically.  This dialog box is resizable.

### Dialog Box Options {#dialog-box-options .heading3}

**Update features in**

Lists all writable feature classes, reference features, categorized
features, queries, and select set objects in the warehouse. All queries
(both read-only and read-write) from the Queries and Categories folders
are listed.  Select an item containing feature attributes to be updated.

**Attributes to update**

**Name**

Select the attribute in the selected feature class or query that is to
be updated. One or more attributes may be edited before clicking
**Apply**.

**Value**

Enter or edit the values for one or more attributes in the selected
feature class, query, or select set object.  Your can right click in any
**Value** field to open a right-click menu with the options **Length**,
**Area**, and **Perimeter**; then select on of these to append the
corresponding fully qualified expression (the default workspace values
are used, that is, units of measure, such as distance or area) to the
value string.

**Enable undo and logging**

Uncheck this check box to disable logging (undo group creation and
modification logging) when updates are being performed.  Undo will NOT
be available after processing.

**Expression**

Click to open the
[Expression](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008
.jumptemplate target="_self"} dialog box to form a mathematical
expression for the selected attribute.

**Clear**

Click to delete the entered value for the current attribute field.

**Clear All**

Click to delete all entered values for the selected feature.

**Apply**

Click to apply all entered values for the selected feature.

**Close**

Click to dismiss the dialog box.
