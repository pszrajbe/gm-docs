#### Add Links {#t341712 .heading4}

**Add Conflation Links** allows you to manually link features.  If
linking a line feature to a line feature, you can select segments along
the linear features or select the whole feature to link.  If you are not
linking line-to-line, select the features for linking.  In each case,
when locating occurs, the located feature\'s class name is compared
against the feature class match selected from the Add Conflation Links
dockable control.  If the names match, the feature is located.  If the
names do not match, the feature is not located.

When you select features in this command, the selected start points, end
points, and other line demarcations are represented visually by certain
styles that are assigned by default.  For information on the default
style definitions or to find out how to change the defaults, see
[Default Styles in Conflation / Add Conflation
Links](default_styles_in_conflation.htm "Default Styles in Conflation"){#h342192
.jumptemplate target="_self"}.

### Before You Begin {#before-you-begin .heading3}

The procedure for manually adding features depends on the type of
feature class.  There is one procedure for linking linear feature
classes to linear feature classes, and a different procedure for linking
all other types of feature classes.  The procedures are described below.
 Both procedures assume you have already created [conflation link
queues](create_link_queues.htm "Creating Link Queues"){#h342193
.jumptemplate target="_self"}.

### Tips for Selecting Features {#tips-for-selecting-features .heading3}

- If you want to select an entire feature, hold down the CTRL key while
  clicking.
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
  that is closest to the click is used for the start or end point.

### Procedure for Linking Linear Feature Classes {#procedure-for-linking-linear-feature-classes .heading3}

1.  Select **Toolbox \> Conflation \> Add Links**.

    *The* **Add Conflation Links** *dockable control displays.*

    ![](o342173.png){#f342173 .hgdalloutputslinkedgeomediatemplate
    height="68" width="731" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  In the **Rules connection** field, select a connection from a list
    of open connections within the GeoWorkspace that contains conflation
    rules.  The rules connection you select is saved as a user
    preference.

3.  In the **Feature class matches** field, select a linear-to-linear
    feature class match.  The match you select is saved as a user
    preference.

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

    ![](o537969.png){#f537969 .hgdalloutputslinkedgeomediatemplate
    height="121" width="648" vspace="0" hspace="0" align="bottom"
    border="0"}

    In this example, Interstates and Roads will be used for locating
    features.

    The initial view of the Interstates and Roads in the Queued Edit Map
    Window is shown below.  The C1_Interstates feature class contains
    two features, and the C2_Roads feature class contains three
    features.

    ![](o342174.png){#f342174 .hgdalloutputslinkedgeomediatemplate
    height="176" width="614" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Hover over the first feature to be linked.

    *The feature highlights.*

    ![](o342175.png){#f342175 .hgdalloutputslinkedgeomediatemplate
    height="176" width="614" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Click to identify the start point.

    *An* **X** *is placed at the click.*

    ![](o342176.png){#f342176 .hgdalloutputslinkedgeomediatemplate
    height="176" width="614" vspace="0" hspace="0" align="bottom"
    border="0"}

6.  Hover over the next feature to be linked.

    *The feature highlights.*

    ![](o342177.png){#f342177 .hgdalloutputslinkedgeomediatemplate
    height="176" width="586" vspace="0" hspace="0" align="bottom"
    border="0"}

7.  Click to identify the end point.

    *All interconnected features are highlighted.  An* **X** *is placed
    at the click.*

    ![](o342178.png){#f342178 .hgdalloutputslinkedgeomediatemplate
    height="176" width="563" vspace="0" hspace="0" align="bottom"
    border="0"}

    *Note that now, as the cursor is moved, a temporary rubber band line
    is drawn from the start point of the first selected feature to the
    active cursor position.*

    *Rubber band view:*

    ![](o342179.png){#f342179 .hgdalloutputslinkedgeomediatemplate
    height="176" width="560" vspace="0" hspace="0" align="bottom"
    border="0"}

8.  Hover over the second line feature to be linked.

    *The feature is highlighted.*

    ![](o342180.png){#f342180 .hgdalloutputslinkedgeomediatemplate
    height="176" width="560" vspace="0" hspace="0" align="bottom"
    border="0"}

9.  Click to identify the start point of the second feature.

    *An* **X** *is placed at the click.*

    ![](o342181.png){#f342181 .hgdalloutputslinkedgeomediatemplate
    height="176" width="614" vspace="0" hspace="0" align="bottom"
    border="0"}

    *Note that now, as the cursor is moved, a temporary rubber band line
    is drawn from the end point of the first selected feature to the
    active cursor position.*

    *Rubber band view:* ![](o342182.png){#f342182
    .hgdalloutputslinkedgeomediatemplate height="176" width="614"
    vspace="0" hspace="0" align="bottom" border="0"}

10. Hover over the next line feature to be linked.

    *The feature is highlighted.*

    ![](o342183.png){#f342183 .hgdalloutputslinkedgeomediatemplate
    height="176" width="557" vspace="0" hspace="0" align="bottom"
    border="0"}

11. Click to identify the end point.

    *All interconnected features are highlighted.  An* **X** *is placed
    at the click.*

    ![](o342184.png){#f342184 .hgdalloutputslinkedgeomediatemplate
    height="176" width="593" vspace="0" hspace="0" align="bottom"
    border="0"}

    *The link segments are shown.  In this case, the internal nodes of
    the \"link from\" segment are projected perpendicularly to the
    \"link to\" segment because the* **Use relative length projection**
    *check box was not checked.*

    ![](o342185.png){#f342185 .hgdalloutputslinkedgeomediatemplate
    height="151" width="614" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![](17665.gif){#f17665 .alialloutputsgraphic height="14" width="35"
    vspace="0" hspace="0" align="bottom" border="0"}  If you had checked
    the **Use relative length projection** check box, the links would
    appear as shown below.  In this case, the links are not projected
    perpendicularly but instead are projected so that matching link
    segments have the same relative length to their corresponding linked
    path.

    ![](o342186.png){#f342186 .hgdalloutputslinkedgeomediatemplate
    height="119" width="496" vspace="0" hspace="0" align="bottom"
    border="0"}

    *A confirmation dialog box displays.*

    ![](o537972.png){#f537972 .hgdalloutputslinkedgeomediatemplate
    height="172" width="319" vspace="0" hspace="0" align="bottom"
    border="0"}

12. Click **Yes**.

    *The link is created in the* **GMFLinear_Linked** *queue.*

### Procedure for linking nonlinear feature classes {#procedure-for-linking-nonlinear-feature-classes .heading3}

The following workflow is used when linking feature class matches other
than linear-to-linear.

1.  Select **Toolbox \> Conflation \> Add Links**.

    *The* **Add Conflation Links** *dockable control displays.*

2.  In the **Rules connection** field, select a connection from a list
    of open connections within the GeoWorkspace that contains conflation
    rules.  The rules connection name is saved as a user preference.

3.  In the **Feature class matches** field, select a feature class match
    that is not a linear-to-linear match.

    In this example, Lakes and Roads will used for locating features.

    ![](o342188.png){#f342188 .hgdalloutputslinkedgeomediatemplate
    height="68" width="731" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Hover over the first feature to be linked.

    *The feature highlights.*

    ![](o342189.png){#f342189 .hgdalloutputslinkedgeomediatemplate
    height="210" width="208" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Click to select the feature.

6.  Hover over the second feature to be linked.

    *The feature highlights.*

    ![](o342190.png){#f342190 .hgdalloutputslinkedgeomediatemplate
    height="210" width="208" vspace="0" hspace="0" align="bottom"
    border="0"}

7.  Click to select the feature.

    *A confirmation dialog box displays.*

    ![](o537972.png){#f537972_1 .hgdalloutputslinkedgeomediatemplate
    height="172" width="319" vspace="0" hspace="0" align="bottom"
    border="0"}

    *The link is created in the queue of the geometry type of the
    feature class match according to the following table.  For example,
    if the feature class match was between cities (geometry type is
    point) and highways (geometry type is line), the link is created in
    the GMFPoints_Linked queue.*

      ---------------------------- ------------------------------
      **This geometry type\...**   **Goes into this queue\...**
      Area to Area                 GMFArea_Linked
      Area to Line                 GMFArea_Linked
      Area to Point                GMFArea_Linked
      Area to Text                 GMFArea_Linked
      Line to Area                 GMFLinear_Linked
      Line to Point                GMFLinear_Linked
      Line to Text                 GMFLinear_Linked
      Point to Area                GMFPoints_Linked
      Point to Line                GMFPoints_Linked
      Point to Point               GMFPoints_Linked
      Point to Text                GMFText_Linked
      Text to Area                 GMFText_Linked
      Text to Line                 GMFText_Linked
      Text to Point                GMFText_Linked
      ---------------------------- ------------------------------
