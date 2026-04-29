## Join Dialog Box {#t131714 .heading2}

Select **Analysis \> Attribute \> Join** to open the **Join** dialog
box. This dialog box lets you create joins between selected attributes
in two feature classes or queries.

### Dialog Box Options {#dialog-box-options .heading3}

**Left side of join**

Use the drop-down list to specify the left feature class or query of the
join.

**Right side of join**

Use the drop-down list to specify the right feature class or query of
the join.

**Available attributes**

Lists the available attributes for the left and right feature classes or
queries.

**Selected attribute pairs**

Displays the pairs of attributes selected for the left and right feature
classes or queries. These are the attribute pairs on which the join
operation is performed.  All pairs in the text box are automatically
removed when either feature class or query is changed.

**Remove (up button)**

Select to removes a pair of attributes from the **Selected attribute
pairs** text box.  This button is enabled only after one or more
attribute pairs are selected.

**Add (down button)**

Select to add the selected pair of attributes to the **Selected
attribute pairs** text box.  This button is enabled after an attribute
is selected from both the left and right side of the join.

**Attributes**

Click to open the **Schema Projection** dialog box, which lists all
attributes in the output recordset.  You can select, rename and/or
reorder the attributes using this dialog box.

**Type of join**

Lists the types of joins available.

**Inner**

Specifies that the type of join to be performed is an inner join. An
inner join is one in which rows are joined only if the value from the
left field matches the corresponding value in the right field. Any rows
from the left or right feature class that do not match are not joined.

**Left outer**

Specifies that the type of join to be performed is a left outer join. A
left outer join is one in which all rows from the left feature class are
preserved. However, only matching rows from the right feature class are
preserved. Any rows from the right feature class that do not match are
not joined.

**Right outer**

Specifies that the type of join to be performed is a right outer join. A
right outer join is one in which all rows from the right feature class
are preserved. However, only matching rows from the left feature class
are preserved. Any rows from the left feature class that do not match
are not joined.

**Full outer**

Specifies that the type of join to be performed is a full outer join. A
full outer join is one in which all rows from both feature classes are
preserved. Any rows that have unmatched values from the two feature
classes are assigned null values.

**Output join as query**

Specifies the output query name and optional description assigned to the
join.

**Query name**

Specifies the name of the output query. Use the default name or type
another name.

**Description**

Enter an optional description for the query.

**Display join in map window**

Specifies that a new join will be displayed in a map window.

**Map window name**

Specifies the map window in which the new join is displayed. Accept the
default name or use the drop-down list to select another map window.

**Style**

Use the default style in which to display the join in the map window;
or, to change the style, click **Style** to access the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box.

**Display join in data window**

Specifies that a new join will be displayed in a data window.

**Data window name**

Specifies the data window name in which the new join is displayed.
Accept the default name, or use the drop-down list to select another
data window.
