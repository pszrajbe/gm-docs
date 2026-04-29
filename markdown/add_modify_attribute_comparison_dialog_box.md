#### Add/Modify Attribute Comparison Dialog Box {#t341803 .heading4}

The **Add Attribute Comparison** dialog box displays when you select
**Toolbox \> Conflation \> Conflation Rules**, select a rules
connection, select a feature class match, click **Attribute
Comparisons**, and click **Add**.

The **Modify Attribute Comparison** dialog box displays when you select
**Toolbox \> Conflation \> Conflation Rules**, select a rules
connection, select a feature class match, click **Attribute
Comparisons**, and click **Modify**.

This dialog is used to define the relationship to check between feature
attributes in Connection 1 and feature attributes in Connection 2.  For
example, you may want to consider only features with matching feature
IDs.  You can define a comparison to find and consider all features in
Connection 1 that have an ID equal to all features in Connection 2 for
the selected feature class pair.

### Dialog Box Options {#dialog-box-options .heading3}

**Connection 1**

Select from a list of all the attributes for the selected feature class
in Connection 1.

**Relationship**

Select from a list of relationships that can be associated between
features.

**Closest** - Match the features whose numeric attribute values are the
closest.

**Equal** - Match the features whose attribute values are equal.

**Highest** - Match the features whose numeric attribute values are the
highest.

**Lowest** - Match the features whose numeric attribute values are the
lowest.

**Latest** - If a date attribute is used, match the features whose
attribute values have the most recent date.

**Oldest** - If a date attribute is used, match the features whose
attribute values has the oldest date.

**Like** - Match the features whose string attribute value is like the
pattern defined in the rule.

**Connection 2**

Select from a list of all the attributes for the selected feature class
in Connection 2.
