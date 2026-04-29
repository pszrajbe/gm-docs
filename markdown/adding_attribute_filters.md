###### Adding Attribute Filters {#t341701 .heading6}

Feature class matches can be further refined by adding filters.
Attribute filters are used to determine which features are processed for
potential linking.  Only features that meet the criteria of the filter
are used in the linking process.

For example, if you match between two \"roads\" feature classes and you
do not add an attribute filter, *all* roads will be considered for
linking regardless of attribution.  To limit the set of roads to local
roads only, you would define an attribute filter.

When using filters, a thorough knowledge of the data is required in
order to establish correct linking. For example, the attribute for road
type in Connection 1 may have a value of A41 for a local road, while the
attribute for road type in Connection 2 may have a value of 1700208.

Additional filters can be applied to a feature class match. In the
example above, only local roads will be considered for linking.  Another
filter may be needed to link unpaved roads. Yet another may be needed
for roads under construction, and so on.

### Procedure {#procedure .heading3}

1.  On the **Feature Class Rules** tab, select a feature class match.

2.  Click **Attribute Filters**.

    ![](o342109.png){#f342109 .hgdalloutputslinkedgeomediatemplate
    height="535" width="609" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  On the **Attribute Filters** dialog box, click **Add**.

    ![](o342046.png){#f342046 .hgdalloutputslinkedgeomediatemplate
    height="272" width="572" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Follow these steps to define the Connection 1 filter:
    1.  On the **Add Conflate Data Rules Attribute Filter** dialog box,
        click **Filter** below the **Connection 1 filter** box. This
        will display a **Filter** dialog box for the feature class from
        Connection 1.

        ![](o342110.png){#f342110 .hgdalloutputslinkedgeomediatemplate
        height="334" width="407" vspace="0" hspace="0" align="bottom"
        border="0"}

    2.  On the **Filters** dialog box, select an attribute, and click
        the down arrow to place the value in the **Filter** box.

    3.  Select an operator from one of the **Operators** buttons or from
        the drop-down list.  If you use the drop-down list, click the
        down arrow below the operators.

    4.  Type a known value, or click **Show Values**.

    5.  If you selected **Show Value**s, select one of the displayed
        values, and click the down arrow below the **Values** box.
         Continue to build the expression in this way.

        ![](o342047.png){#f342047 .hgdalloutputslinkedgeomediatemplate
        height="339" width="505" vspace="0" hspace="0" align="bottom"
        border="0"}

    6.  When the expression is complete, click **OK**.

        *The expression displays on the* **Add Attribute Filter**
        *dialog box.*

        ![](o342048.png){#f342048 .hgdalloutputslinkedgeomediatemplate
        height="334" width="407" vspace="0" hspace="0" align="bottom"
        border="0"}

5.  Define the Connection 2 filter.
    1.  On the **Attribute** **Filters** dialog box, click **Filter**
        below the **Connection 2 filter** box. This will display a
        **Filter** dialog box for the feature class from Connection 2.

    2.  Repeat the same procedure described above for Connection 2.

        ![](o342049.png){#f342049 .hgdalloutputslinkedgeomediatemplate
        height="339" width="505" vspace="0" hspace="0" align="bottom"
        border="0"}

    3.  Click **OK**.

        *The expression displays on the* **Add Attribute Filter**
        *dialog box.*

        ![](o342050.png){#f342050 .hgdalloutputslinkedgeomediatemplate
        height="334" width="407" vspace="0" hspace="0" align="bottom"
        border="0"}

6.  Click **OK**.

    *The filters display on the* **Attribute Filters** *dialog box.*

    ![](o342051.png){#f342051 .hgdalloutputslinkedgeomediatemplate
    height="272" width="572" vspace="0" hspace="0" align="bottom"
    border="0"}

7.  If you want to modify or delete a filter, select the filter and
    click **Modify** or **Delete**.

8.  When you are satisfied with the filter, click **Close**.

9.  If you want to create a report showing the attribute filters, click
    **Report** on the **Manage Conflation Rules** dialog box.

    *The report displays in your text editor.*

10. Click **Save** to save to the existing connection, or click **Save
    As** to save to a different connection.
