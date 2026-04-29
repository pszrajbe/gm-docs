##### Setting Default Parameters for Edge Match Rules {#t341681 .heading5}

Before you create new feature class match rules, you can set the default
parameter values that will be assigned to new rules.  You can also
assign the new default values to existing rules.

### Procedure {#procedure .heading3}

1.  On the **Add/Modify Edge Match Class Matches** dialog box, select a
    feature class match, and click **Add/Modify Rules**.

    ![](o342035.png){#f342035 .hgdalloutputslinkedgeomediatemplate
    height="515" width="577" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  On the **Add/Modify Edge Match Rules** dialog box, click **Default
    Parameters**.

    ![](o342036.png){#f342036 .hgdalloutputslinkedgeomediatemplate
    height="593" width="707" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  On the **Detection** tab of the **Default Parameters** dialog box,
    enter new parameter values for the defaults you want to change.  The
    parameters are explained below.

    ![](o342037.png){#f342037 .hgdalloutputslinkedgeomediatemplate
    height="347" width="207" vspace="0" hspace="0" align="bottom"
    border="0"}

    **XY separation** - If the distance from the endpoints of two lines
    is less than the **XY separation** value, the features are
    considered for edge matching. Features with an xy separation of
    \'0\' or within a GeoMedia positional tolerance are coincident and
    are already edge matched.

    **Use optional parameters -** Select this check box if you want to
    set the defaults for the following parameters:

    **Orientation** - If the angle between the ending segments of two
    lines is less than the **Orientation** value, the two lines are
    considered for matching.  The valid range is 0 to 90 degrees.

    In general, only the ending segments of the two features are used to
    determine the angle of orientation.  However, if the line contains
    significant variation in the xy location of its vertices within a
    relatively short distance from the endpoint of the line, the ending
    segment may not give an accurate portrayal of the orientation of end
    of the line.  In this case, a least squares fit of the ending
    portions of the lines is used to give a more accurate measurement of
    the orientation.

    **Z offset** - If the difference in the Z coordinate of two matching
    line endpoints is less than the **Z offset** value, the two edges
    are considered for matching.

4.  Click the **Resolution** tab.  Enter new values for the defaults you
    want to change.  The parameters are explained below.

    ![](o342038.png){#f342038 .hgdalloutputslinkedgeomediatemplate
    height="347" width="207" vspace="0" hspace="0" align="bottom"
    border="0"}

    **Adjustment weights**

    **Feature class 1 weight**

    The amount of influence Connection 1 has in determining merge
    points.  The sum of this field and the **Feature class 2 weight**
    field equals 100.  Assigning a value to either of these fields
    causes the other field to adjust accordingly.

    **Feature class 2 weight**

    The amount of influence Connection 2 has in determining merge
    points.  The sum of this field and the **Feature class 1 weight**
    field equals 100.  Assigning a value to either of these fields
    causes the other field to adjust accordingly.

    **Adjustment distance**

    The distance that dictates how far along a line the adjustment of
    its geometry should occur.  This parameter is displayed in the
    distance units set on the **Units and Formats** tab of the
    **GeoWorkspace Coordinate System** dialog box.

    **Use \_\_\_ X the XY separation distance as the default adjustment
    distance**

    If you want to use a multiple of the XY separation distance as the
    default adjustment distance for edge matching features, select this
    field, and type a multiplier.

5.  Click **OK**.

    *The next time you add a rule, the new values will be used as the
    default values.*

6.  If you want to reset the parameter values on an existing rule to use
    the new values, select the rule, and click **Reset To Defaults**.

    ![](o342039.png){#f342039 .hgdalloutputslinkedgeomediatemplate
    height="593" width="707" vspace="0" hspace="0" align="bottom"
    border="0"}

    *A confirmation box asks you to confirm the reset.*

    ![](o537419.png){#f537419 .hgdalloutputslinkedgeomediatemplate
    height="172" width="494" vspace="0" hspace="0" align="bottom"
    border="0"}

7.  Click **Yes**.

    *The parameter values for the rule are updated.*

    ![](o342041.png){#f342041 .hgdalloutputslinkedgeomediatemplate
    height="55" width="590" vspace="0" hspace="0" align="bottom"
    border="0"}
