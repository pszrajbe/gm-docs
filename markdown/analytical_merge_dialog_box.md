## Analytical Merge Dialog Box {#t131019 .heading2}

Select **Analytical Merge** to open this dialog box and to merge
features from a feature class or query, as well as to aggregate
attributes for those features into a single output feature.

### Dialog Box Options {#dialog-box-options .heading3}

**Merge features in**

Select the feature class or query to be merged.

**Merge criteria**

Select the criteria by which features are to be merged.

**All**

Specifies that all input features will be merged into a single output
feature.

**Touching**

Specifies that features touching each other will be merged into a single
output feature.

**By attribute**

Specifies that features sharing equivalent attribute values will be
merged into a single output feature.  If this option is selected, the
**Attributes** box is enabled and one or more attributes should be
chosen.

**By attribute and touching**

Specifies that features sharing equivalent attribute values and that are
touching will be merged into a single output feature.  If this option is
selected, the **Attributes** box is enabled and one or more attributes
should be chosen.

![](17665.gif){#f17665 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} If you select either of
the two attribute-based criteria, the **Attributes** list is populated
with the names of all displayable attributes of type Text, Byte,
Integer, Long, Single, Double, Currency, Boolean, Memo, and Date (but
not LongBinary, and GUID), from which you can select one or more
attributes to be used for determining if features should be merged based
on equivalence of attribute values.

**Attributes**

Contains the names of all displayable attributes.  Select one or more
attributes to be used for determining if features should be merged based
on equivalence of attribute values.   This option is enabled only when
**By attribute** or **By attribute and touching** are chosen as the
merge criterion.

**Output functional attributes**

Allows you to specify output functional attributes.  Some output
functional attributes are created by default, according to the input
data and merge criteria.  You may delete, change, or add more.  If the
input feature class or query is spatial or graphic, and output
functional attribute is automatically created for the merged geometry.
 The functional attribute name is the same as the primary geometry field
of the input data, and the expression is
\"MERGE(\<PrimaryGeometryField\>)\", where \<PrimatryGeometryField\> is
the name of the field.  This field is enabled only when an input feature
class or query has been selected.  At least one functional attribute
must be defined.

**New**

Select to open the **[Functional
Attribute](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008
.jumptemplate target="_self"}** dialog box to define additional
functional attributes.

**Properties**

Select to open the **Functional Attribute** dialog box to edit and/or
review attribute properties.

**Delete**

Select to delete functional attributes.

![](17665.gif){#f17665_1 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} In defining a
functional attribute, you can use the buttons to the right of the Output
functional attributes field or the [Functional Attributes right-click
menu](functional_attributes_right_mouse_menu.htm "Functional Attributes Right-Click Menu"){#h131020
.jumptemplate target="_self"}.  The menu contains shortcuts for creating
common functional attribute definitions.

**Output merge as query**

Allows you to store the results of the merge by creating a new query or
appending to an existing query.

**Query name**

Accept the default query name, or enter a new name.

**Description**

Enter a description for the new query, or edit an existing description.
 (Optional)

**Display merge in map window**

Select to display the results of the merge in a map window.

**Map window name**

Accept the existing map window, or enter a new map window name.

**Style**

Select to open the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box and to specify a new display
style for the merge results.

**Display merge in data window**

Select to display the results in a data window.

**Data window name**

Accept the existing data window, or enter a new data window name.
