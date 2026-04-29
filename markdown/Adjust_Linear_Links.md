#### Adjust Linear Links {#t341714 .heading4}

**Adjust Linear Conflation Links** allows you to adjust the end points
of linear linked features in the **Queued Edit Map Window**.  When the
end point is moved to the new location, the geometry of the linked
feature is updated to reflect the new position of the link along the
original feature.

When you select features in this command, the selected start points, end
points, and other line demarcations are represented visually by certain
styles that are assigned by default.  For information on the default
style definitions or to find out how to change the defaults, see
[Default Styles in Conflation / Adjust Linear Conflation
Links](default_styles_in_conflation.htm "Default Styles in Conflation"){#h342200
.jumptemplate target="_self"}.

### Tips for Selecting Features {#tips-for-selecting-features .heading3}

- If multiple features are within the locate tolerance at the cursor
  position, an ellipsis is displayed indicating that you can use
  [PickQuick](javascript:void(0) "PickQuick"){#h342194
  .popuponclicktemplate onclick="togglePopup('342194','h342194')"
  target="_self"} to select a feature.

  ::: {#d342194 .popuponclick style="display:none"}
  [![Close](close.gif){align="right"
  border="0"}](javascript:hidePopup('342194'))
  A tool that helps you to select map objects that overlap or objects
  that are hidden by other objects. When multiple objects are within the
  locate zone of the cursor, the cursor changes to an ellipsis (three
  dots) and you click the mouse to display the PickQuick.

  ![](o342514.png){#f342514 .hgdalloutputslinkedgeomediatemplate
  height="56" width="200" vspace="0" hspace="0" align="bottom"
  border="0"}

  As you move the pointer over the numbers on the PickQuick, the
  corresponding elements highlight.  When the element that you want
  highlights, click the corresponding number to select it.
  :::
- When using **PickQuick**, the point of the selected linear feature
  that is closest to the click is used for the adjusting the line.

### Procedure {#procedure .heading3}

1.  Select **Toolbox \> Conflation \> Adjust Links**.

    *An example of the initial view of the geometry in the* **Queued
    Edit Map Window** *is shown below.  In this example, the dark red
    line will be lengthened.*

    ![](o342195.png){#f342195 .hgdalloutputslinkedgeomediatemplate
    height="186" width="174" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Hover the cursor over the linear feature to be adjusted.  (Only
    linked features highlight.)

    *The feature highlights.  (Note that only features from the queue
    will highlight during this command.)*

    ![](o342196.png){#f342196 .hgdalloutputslinkedgeomediatemplate
    height="179" width="177" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Click the end point you want to adjust.

    *The original geometry highlights underneath the linked geometry.
     Black* **X** *symbols are placed at the start and end points.*

    ![](o342197.png){#f342197 .hgdalloutputslinkedgeomediatemplate
    height="178" width="169" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Drag the end point of the linked geometry to the new location.

    *As you drag along the original feature, the rubber band displays.*

    ![](o342198.png){#f342198 .hgdalloutputslinkedgeomediatemplate
    height="170" width="159" vspace="0" hspace="0" align="bottom"
    border="0"}

    *When the mouse button is released, the geometry is updated to show
    the new end point.*

    ![](o342199.png){#f342199 .hgdalloutputslinkedgeomediatemplate
    height="184" width="171" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Return to Step 2 to continue adjusting geometry or press ESC to exit
    the command.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The primary key can
    no longer be a non-integer data type beginning with version 6.1.2
    (that is, it must be a short, integer or long data type). Therefore,
    if "Feature class matches" were defined by the **Manage Conflation
    Rules** command with a version prior to version 6.1.2, they can
    reference feature classes that contain a non-integer primary key as
    the data type. If such a condition exists the error message below
    will display when processing the **Add Links** command.

    ![](o537975.png){#f537975 .hgdalloutputslinkedgeomediatemplate
    height="123" width="648" vspace="0" hspace="0" align="bottom"
    border="0"}
