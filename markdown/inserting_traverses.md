##### Inserting Traverses in GeoMedia Professional {#t131566 .heading5}

**Insert Traverse** (GeoMedia Professional tier) is designed to provide
precision coordinate geometry input of line and area features from
precise data sources (for example, registered survey/plat maps, parcel
deed and title documents, roadway and utility maps, and so forth). As
the data is input, the geometry can be dynamically displayed in the map
window. Once defined, you can insert the data into a read-write
warehouse and/or save the traverse input to an ASCII *.trv* file. The
*.trv* file can be reloaded later for editing or used in the creation of
subsequent linear or area features.\
 \
When defining the primary area feature, you can optionally designate the
component linear feature for each leg of the traverse. For example, when
defining a rectangular parcel feature, you could define the eastern
boundary to be a street right-of-way, the northern boundary to be a
county line, the western boundary to be a street right-of-way, and the
southern boundary to be highway right-of-way feature class. In this
example, an area feature class record will be created for the parcel
polygon and each of the boundary legs will also have linear feature
class records created. By setting the **Maintain coincidence** option,
the geometry of the individual boundary legs can be edited, and the
parcel polygon geometry will automatically be updated by the system.\
 \
When you select a compound geometry feature class as the primary feature
class, **Insert Traverse** creates an area geometry for the primary
feature. On the other hand, when you select a compound geometry feature
class as the *component* feature class, a linear geometry is created for
each component feature.\
 \
The type of information you enter depends on the feature being created
and on the traverse type (**Start_Point**, **Point**, **Line**,
**Jump_Line**, **Arc**, or **End**). There are three ways to enter
geometry information for **Insert Traverse**:

- Type the traverse data directly into the grid or dimension frame of
  the **[Insert
  Traverse](insert_traverse_dialog_box.htm "Insert Traverse Dialog Box"){#h131567
  .jumptemplate target="_self"}** dialog box.
- Specify points and lines in the map window.
- Load an existing *.trv* file containing previously saved traverse
  data.

Depending on your workflow, you may use a combination of these methods
while defining a traverse. If an existing line in the map window has the
correct bearing or azimuth direction and/or distance for the line that
you want to define, you can click two points on the existing line to
obtain the direction from it, and then key in the correct distance on
the **Insert Traverse** dialog box for the line that you are currently
defining.\
 \
**Insert Traverse** inserts data into an existing feature class(es) of
read-write warehouses. It is recommended that you spend time up front
researching the feature class and attribution requirements. You can then
plan and create the feature classes and attribute columns to be used for
**Insert Traverse** data input.\
 

To Input Geometry/Traverse from Precise Geometry Sources

Many precise geometry sources have starting points that are referenced
from regional control points. The following operating sequence is an
example describing a parcel input workflow. This includes input of
control point(s), traverse (jump) lines from the control point to the
parcel Point of Beginning, parcel boundary lines, and the closure of the
parcel using the different input methods of **Insert Traverse**.\
 \
Before using this command, use **Insert Feature** to enter control
points and their coordinates. Use **Add Legend Entries** to add these
control points to the legend and map window display.

1.  Select **Home \> Edit \> Insert \> Insert Traverse**.

2.  Set the **Angular** and **Linear** traverse units.

3.  Select the **Start_Point** traverse type from the **Traverse type**
    drop-down list on the **Insert Traverse** dialog box. You must
    always start a new traverse with **Start_Point** (this is the
    default selection).

4.  Type the coordinates for the control point into the **East** and
    **North** (or **Latitude** and **Longitude** if your method is
    Geographic) **Point dimensions** fields.

    -OR-

    Click **Use Map**, and click to select control point from the map
    window to have the coordinates retrieved for you. (The default
    control point dimension method is Projected.)

5.  Click **Add to Grid** to populate the grid.

    The data is added to the grid and a new, empty row is added with the
    default traverse type of **Line**, and the dimension frame switches
    to show the Line dimensions.

6.  Change the traverse type to **Jump_Line**.

7.  Toggle the line dimensions **Method** if necessary.

8.  Type the correct **Distance** and **Direction**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You could instead
    click **Use Map** (if the linework already exists in the map window
    for the traverse jump line) and snap to two points on the existing
    line*.*

9.  Click **Add to Grid** to populate the grid.

10. Continue using Jump Lines to traverse to the area feature's Point of
    Beginning. The end point of the last Jump line (immediately prior to
    a Line traverse type) will be the start of the feature, and it will
    be the point that an **Adjust** or **Close Feature** after the final
    input will compute closure into*.*

11. For the first boundary line for the feature, set the traverse type
    to **Line**, set the **Primary feature class** of the area feature,
    change the line dimension **Method** (if necessary), enter the
    **Distance** and **Direction**, and, optionally, set the **Component
    feature class** for the individual boundary line.

    -OR-

    If the first boundary line is an arc boundary, set the traverse type
    to **Arc**, set the **Primary feature class** of the area feature,
    toggle the arc dimensions **Method** to the desired method, enter
    the required arc (simple circular curve) parameters, and,
    optionally, set the **Component feature class** for the arc boundary
    line.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}The mandatory arc
    parameter fields are enabled for each arc input method.

12. Click **Add to Grid** to populate the grid.

13. Continue entering boundary line or arc components traversing around
    the area.

14. Click **Close Feature** to insert the final **Line** boundary and to
    close the area feature. **Insert Traverse** automatically inserts
    the **End** traverse type entry into the grid.

    -OR-

    Key in the plat information for the final boundary **Line,** and
    select **Adjust** to have the closure error distributed among the
    legs of the feature. Only the legs that are not Locked in the
    right-hand column of the grid are modified during the **Adjust**
    process. After the adjustment is applied, **Insert Traverse**
    automatically inserts the **End** traverse type entry into the grid.

    The **Calculated traverse** column in the grid is populated with the
    corrected values of bearing and distances or coordinates of the
    **Line/Point** or **Arc Length** features.

15. When you are finished, click **Apply** to insert the primary feature
    and any component features into the warehouse.

    If **[Display Properties dialog for new
    feature](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"}** (under ![Application
    button](o441016.png){#f441016 .hgdalloutputslinkedgeomediatemplate
    height="24" width="45" vspace="0" hspace="0" align="bottom"
    border="0"} **\> Options \> Placement and Editing Tab**) is on, or
    if input is required for any of the selected feature class(es),
    specify the feature attributes on the **Properties** dialog box;
    then click **OK** to exit and to again open the **Insert Traverse**
    dialog box.

16. Click **Save** to save the traverse definition as a *.trv* file, or
    click **Delete All** to delete the definition from grid, and define
    a new feature.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}The closure error of **Insert
Traverse** is meant to identify major input errors by the operator (for
example, if you input a bearing using the wrong direction, transpose an
angle, or type incorrect distance values). If registered plat data is
input correctly, the closure error vector (direction/distance) resulting
from the final boundary **Line** input should be very minimal. The
**Adjust** capability is provided to balance this minimal error evenly
among each leg of the traverse. However, you can lock (or fix)
individual legs. This will prevent the direction and distance of the
leg(s) from being altered and will pass the adjustment to the unlocked
legs. The Bowditch or Compass traverse adjustment method is used to
calculate the closure and to distribute the error among the unlocked
legs of the traverse. If the amount of closure error is greater than the
tolerance that you define to be acceptable, the **Adjust** process will
so indicate and will not complete. You must correct any mistakes that
you may have made or increase the amount of acceptable error. At this
point, you will want to review the traverse data that was input against
the source document(s) and make corrections as needed. If your
adjustment tolerance requirements were too optimistic and the data is
correct, you can increase the amount of acceptable error and select
**Adjust** again.

To load Precision Geometry/Traverse from a *.trv* File

1.  With a read-write connection open, select **Home \> Edit \> Insert
    \> Insert Traverse**.

2.  Click **Load**.

3.  Select the appropriate *.trv* file to populate the grid in the
    **Insert Traverse** dialog box.

    The first two fields of the grid are populated.

4.  Edit the appropriate values. (Optional)

5.  Click **Adjust** to adjust the closing error if the primary feature
    is an area feature class and the feature is not closed, and verify
    that the closure error is within your specified tolerance limit.

    The **Calculated traverse** column in the grid is populated with the
    corrected values for bearing and distances or coordinates of the
    **Line/Point** or **Arc Length** features.

6.  When you are finished, click **Apply** to insert the feature.

    If **[Display Properties dialog for new
    feature](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_2
    .jumptemplate target="_self"}** (under ![Application
    button](o441016.png){#f441016_1 .hgdalloutputslinkedgeomediatemplate
    height="24" width="45" vspace="0" hspace="0" align="bottom"
    border="0"}**\> Options \> Placement and Editing Tab**) is on, or if
    input is required for the selected feature class, specify the
    feature attributes on the **Properties** dialog box; then click
    **OK** to exit and to again open the **Insert Traverse** dialog box.

7.  Click **Save** to save the traverse definition as a *.trv* file.

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If you cancel out of the **Properties** dialog box after entering
  traverse data, you must specify whether all features will be
  discarded, or only the currently highlighted features. If you choose
  to discard the current feature, the current feature is discarded and
  the command continues to the next component feature. **Discard All**
  discards all subsequent component features and exits the command.
- GeoMedia Professional lets you enter new features for feature classes
  that have not been added to the legend; but because the legend
  controls what is displayed in the map window these features will not
  be displayed until you add the legend entry. Setting the
  **Automatically add legend entries** option on the **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_3
  .jumptemplate target="_self"}** tab of the **Options** dialog box will
  automatically add a legend entry for a feature class when it does not
  exist on the legend or setting this option will turn on the display
  mode when it is turned off on an existing entry. This option is set by
  default.
- **Insert Traverse** honors the **Measurement interpretations** setting
  on the **Units and Formats** tab of the **GeoWorkspace** **Coordinate
  System** dialog box. If set to **True (spheroidal)**, the distances
  for all subsequent traverse segments are computed with the curvature
  of the earth taken into account. If set to **Projected (planar)**, the
  distances for all subsequent traverse segments are computed as planar
  distances.
- When using **Insert Traverse**, precision key-ins from outside of the
  dialog box are not supported. To use point input, set the traverse
  type to Point and use the **Longitude/Latitude** or **East/North**
  field on the **Insert Traverse** dialog box to enter the point
  position.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Inserting Feature Geometry](131565.htm){target="_self"}              |
|                                                                       |
| [Inserting a Feature Using a Map                                      |
| Window](inserting_a_feature_using_a_map_pro.htm){target="_self"}      |
|                                                                       |
| [Inserting a Feature using a Data                                     |
| Window](inserting_a_feature_using_a_data.htm){target="_self"}         |
|                                                                       |
| [Inserting Areas by Face (GeoMedia Professional and Advantage         |
| tiers)](inserting_areas_by_face.htm){target="_self"}                  |
|                                                                       |
| [Inserting Areas by Face Interactively (GeoMedia Professional and     |
| Advantage                                                             |
| tiers)](inserting_areas_by_face_interact.htm){target="_self"}         |
+-----------------------------------------------------------------------+
