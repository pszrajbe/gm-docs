##### Label Isolines Example {#t367331 .heading5}

### Isolines labeling for a Linear Feature Class {#isolines-labeling-for-a-linear-feature-class .heading3}

1.  Invoke the command.

2.  Select a linear feature class that was generated with the
    **Isolines** command (for example, Isoline_V1 in the following
    figure) from the **Source** feature class dropdown list.  This list
    will contain only read/write polyline features.  If the selected
    feature is not a polyline feature class having the two attributes
    **IsolineValue** and **Major**, a message box will be displayed
    indicating the feature is invalid.

    ![](o368047.png){#f368047 .hgdalloutputslinkedgeomediatemplate
    height="193" width="395" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Select the Isoline(s) labeling details such as Precision,
    Orientation, Spacing, and Font from the **Labeling details** group
    box.

4.  Click **OK** to execute the command. The command will cycle through
    the recordset of the selected feature class and label the Z values
    for each Isoline, based upon the Isoline labeling details chosen in
    the command dialog.

    ![](o368048.png){#f368048 .hgdalloutputslinkedgeomediatemplate
    height="295" width="528" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  The Grid Analysis progress bar will update accordingly.
