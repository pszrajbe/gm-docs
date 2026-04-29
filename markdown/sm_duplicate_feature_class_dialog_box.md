###### Duplicate Feature Class Dialog Box {#t341744 .heading6}

This dialog box displays when a duplicate feature class name is
encountered while appending one schema to another or when constructing
feature classes and a duplicate feature class name is encountered in the
target connection.

Use this dialog box to specify what action to take when dealing with
duplicate feature class names.

### Dialog Box Options {#dialog-box-options .heading3}

**Rename to**

Renames the feature class name before adding it.  This is the default
selection.  The default name is the feature class name followed by a
number appended for uniqueness.  You have the option of typing in a new
name.

**Replace**

When appending to a schema, replaces the feature class definition with
the new feature class definition.  When  constructing feature classes,
if you select **Replace**, the feature class is deleted and the new one
is added.

**Skip**

Skips the feature class whose name is repeated.  The feature class is
not added to the base schema.

**Apply to all duplicate feature class definitions**

Lets you replace or skip all the duplicate feature class definitions
without further prompting.  This checkbox is only enabled if you select
**Replace** or **Skip**.

**OK**

Renames, replaces, or skips the feature class and dismisses the dialog
box.
