##### Adding Attribute Validation Rules {#t341653 .heading5}

After creating a rule set, you can create attribute validation rules.

You can display a report of all the rules sets and rules in the rules
connection, including the defined queue message names and queue
descriptions.

The example shown in the following procedure creates a rule named
**Route2 Null** that ensures that the route number does not have a null
value.

### Procedure {#procedure .heading3}

1.  In the **Feature class connection** field, select a connection from
    the list of all open connections that contain feature classes.  The
    feature class connection is saved as a user preference.

2.  Double click a field in the **Rule Name** column.  The default rule
    name displays.  The initial default is **Rule 1**.  The default name
    increments by one each time you add a rule; for example, **Rule 2**,
    **Rule 3**, and so on.  If you want to give the rule a different
    name, overtype the default.

    ![](o341889.png){#f341889 .hgdalloutputslinkedgeomediatemplate
    height="58" width="747" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} To sort a column in
    ascending alphabetical order, click the column heading.  To sort the
    column in descending alphabetical order, click the column heading
    again.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you cannot see
    the entire contents of a cell, you can expand the row vertically by
    placing the cursor over the separator between the line numbers.
     When the cursor changes to an up-and-down arrow as shown below,
    drag the separator line up or down to make the row larger.

    ![](o341890.png){#f341890 .hgdalloutputslinkedgeomediatemplate
    height="80" width="112" vspace="0" hspace="0" align="bottom"
    border="0"}

    In a similar way, you can also expand a column horizontally.  Place
    the cursor over the separator between the column headings.  When the
    cursor changes to a left-and-right arrow as shown below, drag the
    separator line left or right to make the column larger.

    ![](o341891.png){#f341891 .hgdalloutputslinkedgeomediatemplate
    height="58" width="225" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Double click the **Feature Class Name** field and type or select a
    feature class.

    ![](o341892.png){#f341892 .hgdalloutputslinkedgeomediatemplate
    height="149" width="752" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  In the **Global** field, leave the field blank if you want the rule
    to be used only to validate the feature class shown in the **Feature
    Class Name** field.

    OR

    If you want the rule to be used to validate all feature classes in
    the connection, double click in the **Global** field.

    *An asterisk displays in the field, indicating that the rule is
    global.*

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you want to
    remove the asterisk, double click the **Global** field again.

5.  If you want to select a message to display if a queue is created,
    double click in the **Queue Message Name** cell, select the
    drop-down arrow, and select a queue message name.

    ![](o341893.png){#f341893 .hgdalloutputslinkedgeomediatemplate
    height="123" width="752" vspace="0" hspace="0" align="bottom"
    border="0"}

    OR

    If you want to create a new queue message, follow these steps.

    1.  Click **Queue Messages**.

    2.  On the **Add/Modify Queue Messages** dialog box, double click
        the **Name** cell of the first empty numbered row, and type a
        name for the message.

        ![](o341894.png){#f341894 .hgdalloutputslinkedgeomediatemplate
        height="239" width="542" vspace="0" hspace="0" align="bottom"
        border="0"}

    3.  Double click the **Description** cell, and type a description.

    4.  Click **OK**.

6.  Define an attribute filter for the rule.  See [Adding Attribute
    Filters](adding_attribute_filters_attrval.htm "Adding Attribute Filters"){#h341881
    .jumptemplate target="_self"}.

7.  (Optional)  Define a multi-value filter for the rule.  See [Adding
    Multi-Value
    Filters](adding_multi-value_filters.htm "Adding Multi-Value Filters"){#h341882
    .jumptemplate target="_self"}.

8.  (Optional)  Define a functional filter for the rule.  See [Adding
    Functional
    Filters](adding_functional_filters.htm "Adding Functional Filters"){#h341895
    .jumptemplate target="_self"}.

9.  If you want to display a rule set report, click **Report**.

10. On the **Rule Set Report** dialog box, select the check boxes next
    to the rule sets you want to report on.

11. Click **OK**.

    *The report displays in your default text editor.*

12. Click **Save** to save the rule sets and rules to the current rules
    connection, or click **Save As** to save to a different connection.
