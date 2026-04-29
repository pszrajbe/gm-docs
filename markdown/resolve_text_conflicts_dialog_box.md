## Resolve Text Conflicts Dialog Box {#t132873 .heading2}

**Vector \> Annotation \> Text and Labels \> Resolve Text Conflicts**
opens this dialog box, which lets you specify information for detecting
and resolving text overprints that occur in feature classes or queries.

### Dialog Box Options {#dialog-box-options .heading3}

**Resolve text conflicts in**

Select a feature class or query from the list of all available text
geometry feature classes and queries.

**Detection criteria**

**Scaling method**

Set the scale setting for processing. The options are **Display scale**,
**Nominal map scale**, and **User-defined**. **Display scale** is the
default.

**Processing scale**

Select to enter a processing scale. This text box is enabled only when
the **User-defined** scaling method has been chosen.  When **Display
scale** or **Nominal map scale** is selected, the text box is read-only,
and the appropriate scale setting is displayed.

**Font**

Select to open the **Font** dialog box and to set the font style
parameters.

**Resolution criteria**

**Automatic**

Select to identify the text conflicts by order of placement.

**Attribute-based**

Select to identify the conflicting text attributes using an attribute
you select from the drop-down list below the toggle as a filter.  The
drop-down list contains a list of all numeric attribute data types for
the selected feature class or query. The default is the first numeric
attribute in the list.

**Retain text with**

Select one of these toggles to determine how the attribute-based
filtering will occur when a conflict is encountered. The options are
**Highest value** and **Lowest value**.

**Highest value**

Select to do attribute-based filtering in descending order.

**Lowest value**

Select to do attribute-based filtering in ascending order.

**Output non-conflicting text as query**

Select to output the non-conflicting text to a query.

**Query name**

Accept the default query name, or enter a new name.

**Description**

Enter a description for the new query, or edit an existing description.
(Optional)

**Output conflicting text as query**

Select to output the conflicting text to a query.

**Query name**

Accept the default query name, or enter a new name.

**Description**

Enter a description for the new query, or edit an existing description.
(Optional)
