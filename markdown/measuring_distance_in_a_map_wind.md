##### Measuring in a Map Window {#t131262 .heading5}

**Home \> Measure \> Measure Distance \> Measure Distance/Area** and
**Measure Area** (GeoMedia Professional) and **Home \> Measure \>
Measure Distance** (GeoMedia Advantage, GeoMedia Essentials, and
GeoMedia Viewer) allow you to use two 2D or 3D measuring methods:

- **Linear** - The distance, elevations, and slopes between two or more
  points
- **Area** - The perimeter and area of a polygon

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} 3D measurement has relevance only
when you snap to the points on the geometry feature (with Z values).

**[Edit \> Select Set
Properties](editing_and_reviewing_feature_im.htm "Working with Feature, Image, and Select Set Properties"){#h131259
.jumptemplate target="_self"}** allows you to perform the following
kinds of measurements:

- The length or area of a contiguous
  [compound](javascript:toggleInline('131191') "compound geometry"){#h131191
  .expandinginlinetemplate target="_self"}[ A combination of point,
  linear, and/or area geometry within the feature class or within a
  single feature. ]{#d131191 .expandinginline style="display:none"}
  [feature](javascript:toggleInline('130859') "feature"){#h130859
  .expandinginlinetemplate target="_self"}[ A geographic entity that is
  represented on a map by geometry and defined by nongraphic attributes
  in the database. A single instance of a feature within a feature
  class.]{#d130859 .expandinginline style="display:none"} (feature
  geometry that has the same geometry type, such as all
  [points](javascript:toggleInline('131091') "point geometry"){#h131091
  .expandinginlinetemplate target="_self"}[ A single dot on a map that
  represents the location of a feature.]{#d131091 .expandinginline
  style="display:none"} , all
  [lines](javascript:toggleInline('130914') "linear geometry"){#h130914
  .expandinginlinetemplate target="_self"}[ A line on a map that
  represents the location of a feature.]{#d130914 .expandinginline
  style="display:none"} , and so on).
- The total area of the discontiguous compound feature.  (If the
  compound feature contains one or more area geometries, irrespective of
  any linear geometries present.  If no area geometries are involved,
  total length of linear geometries (if any) is measured.)

Measurements within the **Measure Distance/Area** command are calculated
using one of three measurement interpretations:  **Projected**,
**True**, or **Paper**, depending on the **Measurement interpretation**
setting on the **Units and Formats** tab of the **GeoWorkspace
Coordinate System** dialog box, which can be accessed by clicking the
**Units and Formats** button on the **Measure Distance/Area** dialog
box.  (When the **Units and Formats** tab is accessed through the
**Measure Distance/Area** dialog box, the title of the dialog box
appears as **Units and Formats**.)  The **Projected** (planar) method
measures on the GeoWorkspace coordinate system\'s projection plane,
which may contain distortions in the distance or area.  The **True**
(spheroidal) method measures on the surface of the ellipsoid described
in the GeoWorkspace coordinate system definition.  **Paper**
interpretation measurements are computed on the paper plane that is
scaled in relation to the projection plane.

Measurement within the **Home \> Properties and Information \> Select
Set** command is calculated using either **Projected** or **True**
measurement interpretation, depending on the **Measurement
interpretation** setting on the **Units and Formats** tab of the
**GeoWorkspace** **Coordinate System** dialog box as accessed from the
**Home \> Properties and Information \> Coordinate System** command.
 Paper interpretation is not available for measurements within the
**Home \> Properties and Information \> Select Set** command.

See [Defining a Coordinate System for a
GeoWorkspace](defining_a_coordinate_sy00000042.htm "Defining a Coordinate System for a GeoWorkspace"){#h130824
.jumptemplate target="_self"} for more information. Measurements are
presented in terms of default units and precision settings, which are
also found on the **Units and Formats** tab.

Once the **Measure Distance/Area** command calculates a measurement, it
appears in the **Measure Distance/Area** dialog box. In addition, the
**Precision Coordinates** control is updated with the coordinate values
of each snapped point found as you move the cursor in the active map
window instead of the coordinate values of the actual cursor position.

To find the area of a feature, right click a single area feature that
you have selected, and select **Select Set Properties** from the pop-up
menu. The area of the feature is listed on the **General** tab. When a
linear feature is selected, the same procedure may be used to find the
length of the feature.

To Measure the Distance/Area

1.  Select ![Application button](o441016.png){#f441016
    .hgdalloutputslinkedgeomediatemplate height="24" width="45"
    vspace="0" hspace="0" align="bottom" border="0"} **\> Options \>
    SmartLocate**, and specify the appropriate locate tolerance.

2.  Select **Home \>** M**easure \> Measure Distance \> Measure
    Distance/Area**.

3.  *Optional:*  Click the **Units and Formats** button; then change the
    measurement interpretation and units to be used for measuring.

4.  *Optional:* Check the **Measure in 3D** check box to show 3D
    measurements in the **Total**, **Elevation delta**, and **Slope**
    fields.

5.  Select the appropriate measuring **Method**: **Linear** (the
    default) or **Area**.

6.  In the map window, click the starting point, and move the mouse to
    draw a dashed line to the second point.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}

    Use snaps during measurement to snap to specific locations.

    When the cursor nears the edge of the map window, the auto-pan
    feature automatically activates.

7.  Click the second point, and move the mouse to the third point, click
    it, and continue in this fashion until you have the measurement you
    want.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Press BACKSPACE to
    delete a previous point measurement.

8.  Right click to clear the measure to start over.

9.  Leave the **Measure Distance/Area** dialog box displayed while you
    work on other tasks, or dismiss it by clicking the **X** on the
    title bar .

``` preformatted
```

To Measure a Feature

1.  Click the **[![](arrowright.gif){#i130872 .expandicon
    border="0"}Select
    Tool](javascript:toggleBlock('130872') "select tool"){#h130872
    .expandingblocktemplate target="_self"}** button.

    ::: {#d130872 .expandingblock style="display:none"}
    A command that allows you to locate map objects and to place them in
    a select set.
    :::

2.  Select a linear, area, or compound feature geometry. Specify which
    geometry using the **PickQuick** dialog box, if necessary. See
    [Selecting Map Objects with the Select
    Tool](selecting_map_objects_with_the_s.htm "Selecting Map Objects with the Select Tool"){#h130879
    .jumptemplate target="_self"} and [Using PickQuick to Select Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173
    .jumptemplate target="_self"} for more information.

    The [map
    object](javascript:toggleInline('130900') "map object"){#h130900
    .expandinginlinetemplate target="_self"}[ Features, labels, and
    images that appear in a map window.]{#d130900 .expandinginline
    style="display:none"} highlights.

3.  Select **Home \> Properties and Information \> Select Sets**.

4.  On the **Properties** dialog box, click the **General** tab.

    The measurement appears on the tab.

5.  Do one of the following:
    - Click **OK** or **Cancel** on the **Properties** dialog box, and
      then repeat Steps 2 through 5 to measure other feature geometries.
    - Select another item from the ribbon tab to exit the command.

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The **Measure Distance/Area** command is only available when a [map
  window](javascript:toggleInline('130837') "map window"){#h130837
  .expandinginlinetemplate target="_self"}[ The window in which you view
  feature geometries, images and labels, as well as the North arrow,
  scale bar, and legend.]{#d130837 .expandinginline
  style="display:none"} is active.

- You can use the **Units and Formats** tab of the **GeoWorkspace
  Coordinate System** dialog box to specify the units, precision and
  measurement interpretation method of distance, length, and area
  calculations; ![Application button](o441016.png){#f441016_1
  .hgdalloutputslinkedgeomediatemplate height="24" width="45" vspace="0"
  hspace="0" align="bottom" border="0"}**\> Options \> Map Display** to
  specify the highlight color for measurement; and ![Application
  button](o441016.png){#f441016_2 .hgdalloutputslinkedgeomediatemplate
  height="24" width="45" vspace="0" hspace="0" align="bottom"
  border="0"}**\> Options \> SmartLocate** to specify autopanning as you
  measure. See [Setting
  Options](setting_options.htm "Setting Options"){#h130882 .jumptemplate
  target="_self"} for more information.

- Compound features with mixed geometry types (such as linear and area,
  area and point, and so on) cannot be measured.

- When measuring the distance between points, you can click the right
  mouse button to reset all placed points and to reset the **Measure
  Distance/Area** dialog box fields to 0.

- When using Oracle and measuring areas of features that contain arcs,
  the software reads the three points stored in Oracle to represent the
  arc and generates a GeoMedia ArcGeometry object from them.
   Internally, this object consists of a start point, an end point, a
  radius, a normal vector and a greater than PI flag.  The GeoMedia
  ArcGeometry does not keep track of the original point on the arc that
  is stored in Oracle (nor does it need to in order to do its job).

  For feature measurement involving an arc, the software strokes the
  representation of the arc to a polyline using a very fine tolerance,
  which is calculated by the measurement software to ensure that the
  area measurements are correct to within 0.01 sq. m.  The points
  resulting from stroking (perhaps thousands of them) are then used to
  calculate the measurement.  In GeoMedia, arcs are considered circular
  in the X-Y plane.  Feature length and area measurements within the
  **Edit \> Select Set Properties** command are always 2-D, so these
  measurements always use a (stroked) circular arc, regardless of the
  Z-values for the start and end points of the arc.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Measuring](131655.htm){target="_self"}                               |
|                                                                       |
| [Measuring Angles](measuring_angles.htm){target="_self"}              |
+-----------------------------------------------------------------------+
