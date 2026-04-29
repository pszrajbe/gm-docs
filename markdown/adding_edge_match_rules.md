##### Adding Edge Match Rules {#t341682 .heading5}

When you create a feature class match, a default rule is automatically
created.  You can create additional rules as follows.

### Procedure {#procedure .heading3}

1.  On the **Add/Modify Edge Match Rules** dialog box, click **Add**.

2.  On the **Add Rule** dialog box, type a name for the rule and click
    **OK**.

    ![](o342042.png){#f342042 .hgdalloutputslinkedgeomediatemplate
    height="135" width="290" vspace="0" hspace="0" align="bottom"
    border="0"}

    *The rule displays on the* **Add/Modify Edge Match Rules** *dialog
    box, showing the default parameters*.

    ![](o342043.png){#f342043 .hgdalloutputslinkedgeomediatemplate
    height="593" width="707" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  If you want to change the parameter values of the rule, click in the
    cell containing the value you want to change, and overtype the
    value.

4.  If you want to reset any changed values back to the default values,
    select the row and click **Reset To Defaults**.

5.  If you want to enter the XY separation value by taking a measurement
    in the map window, you can use **Measure XY Separation**.  By
    clicking near and snapping to the endpoints of two features in the
    map window, you instruct the software to use the distance between
    the points as the XY separation parameter for the selected rule.
     When selecting points, all ?snap to? locations are highlighted in
    the map window.  You can select multiple sets of points; the set of
    points with the largest distance is assigned as the XY separation
    parameter.  Follow these steps to use this method:
    1.  Select a rule.

    2.  Click **Measure XY Separation**.

        *The* **Add/Modify Edge Match Rules** *dialog box disappears.
         In the map window, the select cursor appears*.

    3.  Select a feature.

        *The feature is marked with a* **1**.

    4.  Select a second feature.

        *The feature is marked with a* **2**.

    5.  If you want to use the distance between the two features as the
        XY separation distance, double click in the map window.

        *The* **Add/Modify Edge Match Rules** *dialog box redisplays
        with the XY separation updated.*

        OR

        If you want to enter more points, continue selecting features.

6.  If you want to create an attribute filter, see [Adding Attribute
    Filters](adding_attribute_filters_em.htm "Adding Attribute Filters"){#h342044
    .jumptemplate target="_self"}.

7.  If you want to create an attribute comparison, see [Adding Attribute
    Comparisons](adding_attribute_comparisons.htm "Adding Attribute Comparisons"){#h342045
    .jumptemplate target="_self"}.

8.  Click **OK** when the rule is complete.
