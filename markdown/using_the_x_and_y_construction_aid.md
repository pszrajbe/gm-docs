## Using the X and Y Construction Aid {#t131108 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command.  The **X and Y** construction aid allows you to use the
**[X and
Y](x_and_y_dockable_control.htm "X and Y Dockable Control"){#h131109
.jumptemplate target="_self"}** dockable control to type an **X
Easting** value and a **Y Northing** value (**Projection**) or a
**Longitude** and a **Latitude** (**Geographic**) and then to construct
a point at the specified location (X, Y).  You can change the Easting
and/or Northing (or Longitude and/or Latitude) values, and a point is
displayed dynamically in the map window to reflect the specified
location.  You can then click in the map window or press Enter to return
the point to the placement or editing command.  This aid honors the
settings on the **Units and Formats ([Units and Formats Tab in GeoMedia
Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **GeoWorkspace**
**Coordinate System** dialog box.  The default setting for the
coordinate system type (Projection or Geographic) is based on the
**Coordinate system type** setting on
**[General](general_tab_coordinate_system_properties.htm "General Tab (Coordinate System Properties)"){#h130812
.jumptemplate target="_self"}** tab of the **GeoWorkspace Coordinate
System** dialog box.

The **X and Y** right-click menu allows you to select **Cancel
Construction Aid** to end the construction aid and to resume the active
placement or editing command.

The shortcut key for this construction aid is "X".

The following workflow shows an example of using **X and Y** for
constructing a point geometry.  (This construction aid can also be used
with the **Insert Feature**, **Continue Geometry**, **Redigitize
Geometry**, **Split Feature**, and **Edit Geometry** commands.)

1.  With the **Insert Feature** command active, select a feature class
    to place.

2.  Right click to open the **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}** right-click menu.

3.  Select **X and Y** from the menu.

    The **X and Y** dockable control appears, and a point is displayed
    at location (0,0).  Note:  You may not be able to see the point if
    you are not in the right spot in the map window.

4.  Specify the appropriate coordinate type.  (The labels on the
    dockable control will change to reflect the chosen coordinate type.
     The units are changed appropriately based on the GeoWorkspace
    coordinate system.)

5.  Type the appropriate value into the **X Easting/Longitude** text
    box.

6.  Type the appropriate value into the **Y Northing/Latitude** text
    box.

7.  Press Enter, or click in the map window to place the point at the
    specified location.

    The **X and Y** dockable control remains, keeping the same X and Y
    values that you previously entered.

8.  Press Esc, or right click in the map window to select **Cancel
    Construction Aid** from the right-click menu, to exit the
    construction aid, and to return to the controlling placement or
    editing command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.
