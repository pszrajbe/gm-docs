##### Adding Attribute Filters {#t341654 .heading5}

An attribute filter defines the valid values and conditions for an
attribute.  A validation error occurs when a tested attribute does not
meet and pass the defined filter.  See examples of attribute filters at
the end of the following procedure.

This procedure for adding attribute filters is part of the [Adding
Attribute Validation
Rules](adding_attribute_validation_rules.htm "Adding Attribute Validation Rules"){#h341880
.jumptemplate target="_self"} procedure.  Having already selected a
**Feature Class Name** on the **Manage Attribute Validation Rules**
dialog box, follow these steps to add an attribute filter.

### Procedure {#procedure .heading3}

1.  Double click the **Filter** field, and use the **Attribute Filter**
    dialog box to define a filter for the rule.

2.  On the **Attribute Filter** dialog box, select an attribute, and
    click the down arrow to place the value in the **Filter** box.

3.  Select an operator from the drop-down list.  Click the down arrow
    below the operators.  Repeat to add more operators as necessary.

4.  In the **Values** field, type an attribute value and click the down
    arrow below the values.

    OR

    Click **Show Values,** select an attribute value, and click the down
    arrow below the values.

    ![](o341896.png){#f341896 .hgdalloutputslinkedgeomediatemplate
    height="339" width="505" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Click **OK**.

6.  Continue to Step 7 of Adding Attribute Validation Rules.

### Examples {#examples .heading3}

**Example of a Population Check**

To test whether an attribute value is populated, you could use either of
the following filters:

  ---------------------------- --------------------------------------------------------------------
  **RIVER_NAME IS NOT NULL**   In this case, a NULL value causes a validation error.
  **RIVER_NAME is NULL**       In this case, any value other than NULL causes a validation error.
  ---------------------------- --------------------------------------------------------------------

**Example of a Numeric Range Check**

The following filter tests whether an attribute value is within a
specified numeric range.

  ---------------------------------------------- ---------------------------------------------------------------------
  **ROUTE_NUMBER2\>=1 AND ROUTE_NUMBER2\<=65**   Any value less than 1 or greater than 65 causes a validation error.
  ---------------------------------------------- ---------------------------------------------------------------------

**Example of a Character String Check**

The following filter tests whether an attribute value ends in a
specified character string.

  ------------------------------- -----------------------------------------------------------------
  **IF RIVER_NAME LIKE %RIVER**   Any value that does not end in RIVER causes a validation error.
  ------------------------------- -----------------------------------------------------------------

The following values are valid when using the LIKE operator.

+-----------------------------------+-----------------------------------+
| **This value\...**                | **Represents\...**                |
+-----------------------------------+-----------------------------------+
| **\_**                            | Any single character              |
+-----------------------------------+-----------------------------------+
| **%**                             | Zero or more characters           |
+-----------------------------------+-----------------------------------+
| **\#**                            | A single number 0-9.  For         |
|                                   | example:\                         |
|                                   | **\### STREET**\                  |
|                                   | means that any 3 numbers can      |
|                                   | precede STREET.                   |
+-----------------------------------+-----------------------------------+
| **\[charlist\]**                  | The characters enclosed in        |
|                                   | brackets are the only valid       |
|                                   | characters for a single position. |
|                                   |  For example:\                    |
|                                   | **23rd Street Apt \[abc\]**\      |
|                                   | means that the following are all  |
|                                   | acceptable values:\               |
|                                   | **23rd Street Apt a**\            |
|                                   | **23rd Street Apt b**\            |
|                                   | **23rd Street Apt c**             |
+-----------------------------------+-----------------------------------+
