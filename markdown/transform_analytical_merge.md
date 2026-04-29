###### Analytical Merge Transformation {#t342944 .heading6}

Analytical merge transformations let you dynamically merge features from
a feature class as well as aggregate attributes for those features into
a single output feature. In the merge process, you specify the merge
criteria and the output functional attribute(s) that are to be computed
from the input features. The merge criteria can be attribute based,
spatially based, or both. If the merge criteria are attribute based, the
features sharing equivalent attribute values are merged into a single
output feature.

**Merge Criteria Tab**

Lets you define merge criteria by adding fields from the **Available**
fields list on the **Transformations** dialog box to the **Merge
columns** list.  You can then use the **Output Functional Attributes**
tab to define the functional attributes using these fields.

**Merge columns**

Contains the fields that have currently been added. You add a field by
double clicking its name in the **Available fields** list on the
**Transformations** dialog box.

**Remove**

Deletes the field that you select from the **Merge columns** list.

**Output Functional Attributes Tab**

Displays the functional attributes that had previously been defined for
the fields that were added using the **Merge Criteria** tab; in
addition, you can define new output functional attributes by using the
fields in this tab.

**Attributes**

Contains the functional attributes that have been added so far for a
given feature set.  You can add new functional attributes by using the
**Add** button.

**Add**

Adds a new field in the output feature class that is the defined
functional attribute. By default, the name of the new field is
*NewField*, followed by a unique number.

**Remove**

Deletes the selected item from the **Attributes** list.

**Field name**

Lets you change the name of the newly added attribute, or of any entry
in the **Attributes** list that you select.

**Expression**

Displays the valid functional expression for the newly added merge
criteria or accepts a new valid functional expression for a given
attribute. You can check the correctness of an expression by using the
**Validate** button at the top of the **Transformations** dialog box.

**Max Text Length**

This textbox displays the maximum text length, which is 255 by default.
