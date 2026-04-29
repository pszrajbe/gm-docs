###### Add/Edit Globals Dialog Box {#t341738 .heading6}

This dialog box displays when you click **Add/Edit Globals** on the
Schema Manager dialog box.

Use this dialog box to add or edit the named groups and its attributes
of the global schema.  All the global attributes are stored in
*GMFGlobalSchema* schema which is created by the **Schema Manager**
command.  You cannot directly select *GMFGlobalSchema* for edit but any
additions or modifications made to global attributes are stored in this
schema. This dialog box is similar to the [Add/Edit Feature Class
Definitions](sm_add_edit_feature_class_definitions_dialog_box.htm "Add/Edit Feature Class Definitions Dialog Box"){#h342277
.jumptemplate target="_self"} dialog box.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- A named group is a grouping of attributes or geometry features that
  can be manipulated.  It provides a way to quickly assign the same
  attributes to multiple feature classes.  For instance, if you have
  point features that will contain the same attributes, you can create a
  named group with those attributes and select that named group for each
  point feature.
- If you edit or delete an attribute in a named group, those changes are
  reflected automatically in the feature classes containing the named
  group.  Adding an attribute is NOT reflected automatically.

### Dialog Box Options {#dialog-box-options .heading3}

**Named groups**

The list of all the named groups defined in the global schema.  You can
select one group at a time to edit.

**New**

Clears all the fields in the **General**, **Attributes**, and
**Geometry** tabs so you can define a new named group.  The default name
is **NamedGroup** followed by a number to provide a unique name.  You
can add as many feature classes as you want by repeatedly clicking on
the button.  You can edit the group name by using the **Group name**
field on the **General** tab.

**Remove**

Removes the selected named group(s) from the schema.

### Tabs {#tabs .heading3}

[General](sm_aeg_general_tab.htm "General Tab (Add/Edit Globals Dialog Box)"){#h342278
.jumptemplate target="_self"}

[Attributes](sm_aeg_attributes_tab.htm "Attributes Tab (Add/Edit Globals Dialog Box)"){#h342279
.jumptemplate target="_self"}

[Geometry](sm_aeg_geometry_tab.htm "Geometry Tab (Add/Edit Globals Dialog Box)"){#h342280
.jumptemplate target="_self"}

**OK**

Saves the named groups and all associated information defined for the
selected schema and dismisses the dialog.

**Cancel**

Dismisses the dialog box without saving changes.
