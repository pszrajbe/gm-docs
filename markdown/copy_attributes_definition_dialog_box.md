## Copy Attributes Definition Dialog Box {#t131593 .heading2}

Select **[Vector \> Attributes \> Copy \> Copy Attributes
Definition](copying_attribute_definitions.htm "Copying Attribute Definitions in GeoMedia Professional"){#h131591
.jumptemplate target="_self"}** (GeoMedia Professional) to open the
dialog box and to define target and source features and the attributes
to copy.

### Dialog Box Options {#dialog-box-options .heading3}

**Target features**

Select a target feature class or query from a list of the available
feature classes, queries, categories, and reference features from all
currently open read-write warehouse connections.  Attributes from the
source feature class will be copied to the feature class or query that
you select as the target.

**Source features**

Select a source feature class or query from a list of the available
feature classes, queries, categories, and reference features from all
currently open read-only or read-write warehouse connections.
 Attributes from the source feature class will be copied to the target
feature class or query.

**Attributes to copy**

Select attributes to be copied from the list of attributes from the
source and target feature classes.  These attributes can be divided into
two conditions:

- Fields that exist only in the source feature class.
- Fields that exist in both the source and the target feature classes
  with a field definition exactly/partially matching, that is, either
  the data type is the same for both fields or the data type of the
  field in target feature class has greater storage capacity.

**Select All**

Click to select all attributes in the **Attributes to copy** list.

**Unselect All**

Click to unselect all selected attributes in the **Attributes to copy**
list.

**OK**

Click to prepare the required copy definition.  If new attributes are to
be created in the target feature class, the **New Attributes** dialog
box is displayed listing all the new fields and requesting confirmation
that the field metadata in the target feature class should be created.
