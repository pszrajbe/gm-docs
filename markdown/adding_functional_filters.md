##### Adding Functional Filters {#t341656 .heading5}

This optional procedure is part of the [Adding Attribute Validation
Rules](adding_attribute_validation_rules.htm "Adding Attribute Validation Rules"){#h341880
.jumptemplate target="_self"} procedure.  Use it when you want to
include a mathematical function in the filter.

Having already specified a **Rule Name** and a **Feature Class Name** on
the **Manage Attribute Validation Rules** dialog box, follow the steps
below.

### Procedure {#procedure .heading3}

1.  Select a row by clicking the row number.

2.  Click **Functional Filter**.

3.  On the **Functional Filter** dialog box, create the expression using
    the **Categories**, **Functions**, **Attributes**, and the operator
    buttons below the **Expression** area and operator buttons.  The
    **Functional attribute name** must be **BooleanValue**, the **Output
    type** must be **Boolean**, and the **Format** must be
    **True/False**.

    ![](o341903.png){#f341903 .hgdalloutputslinkedgeomediatemplate
    height="461" width="539" vspace="0" hspace="0" align="bottom"
    border="0"}

    In the example shown above, any area value less than or equal to 100
    results in a failure.

4.  Click **OK**.

    *On the* **Manage Attribute Validation Rules** *dialog box, the row
    for that rule shows that a functional filter is defined*.

    ![](o341904.png){#f341904 .hgdalloutputslinkedgeomediatemplate
    height="20" width="669" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Continue to Step 9 of [Adding Attribute Validation
    Rules](adding_attribute_validation_rules.htm "Adding Attribute Validation Rules"){#h341907
    .jumptemplate target="_self"}.
