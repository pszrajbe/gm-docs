##### Adding Multi-Value Filters {#t341655 .heading5}

This optional procedure is part of the [Adding Attribute Validation
Rules](adding_attribute_validation_rules.htm "Adding Attribute Validation Rules"){#h341880
.jumptemplate target="_self"} procedure.  Use it in cases where an
attribute has multiple string values, to define the delimiter that
separates the values, and to determine whether a particular value order
is required.

Having already specified a **Rule Name** and a **Feature Class Name** on
the **Manage Attribute Validation Rules** dialog box, follow the steps
below.

### Procedure {#procedure .heading3}

1.  Select a row by clicking the row number.

2.  Click **Multi-Value Filter**.

3.  On the **Add Multi-Value Filter** dialog box, select an attribute
    name.

4.  In the **Multi-value delimiter** field, type the delimiter that
    separates the values.  Enclose the delimiter in brackets.  For
    example, to use a comma as the delimiter, type \<,\>.

5.  Double click the **Operator field**, and select an operator.

6.  Double click the **Attribute Value** field, and type or select a
    value.

7.  Continue Steps 5 and 6 until the values for this filter are entered.

    ![](o341900.png){#f341900 .hgdalloutputslinkedgeomediatemplate
    height="369" width="406" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} In the case
    illustrated above where the **Attribute Values** are **Colorado,
    California, Idaho, Nevada**, all of these values must be in the list
    for validation to occur.

8.  If you want to enforce the order shown, for example, if Colorado has
    to be before California, and California has to be before Idaho, and
    so on, select the **Enforce value order** check box.

9.  Click **OK**.

    *On the* **Manage Attribute Validation Rules** *dialog box, the row
    for that rule shows that a multi-value filter is defined*.

    ![](o341901.png){#f341901 .hgdalloutputslinkedgeomediatemplate
    height="19" width="645" vspace="0" hspace="0" align="bottom"
    border="0"}

10. Continue to Step 8 of [Adding Attribute Validation
    Rules](adding_attribute_validation_rules.htm "Adding Attribute Validation Rules"){#h341902
    .jumptemplate target="_self"}.
