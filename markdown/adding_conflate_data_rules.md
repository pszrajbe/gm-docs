###### Adding Conflate Data Rules {#t341702 .heading6}

To create conflate data rules, you set up rules by feature class match.
 The rules govern the geometry and attributes that will be selected from
the feature classes for the conflated feature.   You can choose to do
one of the following:

1.  Use the geometry from the Connection 1 or Connection 2 feature
    class.
2.  Use the attributes from the Connection 1 or Connection 2 feature
    class.
3.  Create a custom rule based on a mixture of geometry and attributes
    from both feature classes.

The conflated data is output to either the Connection 1 or the
Connection 2 feature class.

### Procedure {#procedure .heading3}

1.  On the **Manage Conflation Rules** dialog box, select a feature
    class match and click **Conflate data**.

2.  On the **Conflate Data Rules** dialog box, click **Add**.

    ![](o342111.png){#f342111 .hgdalloutputslinkedgeomediatemplate
    height="259" width="583" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  On the **Add Conflate Data Rules** dialog box, select an **Output
    feature class**.  You can select either of the feature classes in
    the feature class match.  When Conflate Data runs, the geometry and
    attributes will be output to this feature class.

    ![](o342112.png){#f342112 .hgdalloutputslinkedgeomediatemplate
    height="542" width="480" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  On the **Output geometry** tab, select whether to use geometry from
    Connection 1 or Connection 2, or select **Use custom rule** if you
    want to use a combination of geometry from Connection 1 and
    Connection 2 based on the conditions in the rule.

    If you select **Use custom rule**, use the fields in the **Determine
    geometry based on attribute(s)** box to define the rule.

    ![](o342113.png){#f342113 .hgdalloutputslinkedgeomediatemplate
    height="542" width="480" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Click **Close**.

    *The rule displays on the* **Conflate Data Rules** *dialog box.*

    ![](o342114.png){#f342114 .hgdalloutputslinkedgeomediatemplate
    height="259" width="583" vspace="0" hspace="0" align="bottom"
    border="0"}

6.  If you want to change the rule, click **Modify**.  Return to Step 3.

7.  If you want to delete the rule, click **Delete**.

8.  Click **Close**.

9.  Continue to add rules for the other feature class matches as needed.

10. Click the **Output attribute names and values** tab.

11. Select the connection that contains the attribute names and values
    you want to use for the output conflated feature class, or select
    **Use custom rule** if you want to use a combination of attributes
    and values based on a rule.

    ![](o342115.png){#f342115 .hgdalloutputslinkedgeomediatemplate
    height="542" width="480" vspace="0" hspace="0" align="bottom"
    border="0"}

12. Click **Close**.

13. Click **Close** on the **Conflate Data** dialog box.

14. If you want to create a report showing the conflate data rules,
    click **Report** on the **Manage Conflation Rules** dialog box.

    *The report displays in your text editor.*

15. Click **Save** to save to the existing connection, or click **Save
    As** to save to a different connection.
