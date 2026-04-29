### Defining a Coordinate System for a GeoWorkspace {#t130807 .heading3}

A coordinate system provides a way to associate a geographic coordinate
to each model coordinate in the GIS storage space. The data residing in
the storage space can be characterized by its *accuracy* (deviation from
the \"true\" geographic location) and by its *precision* (the level of
detail). The typical data set has an accuracy of no better than 1
centimeter. However, software and hardware advancements allow the GIS to
maintain and exhibit levels of precision that are below 1 centimeter.

The software stores geographic data with reference to one of many
possible coordinate systems. These coordinate systems provide the
mathematical basis for relating the features in your study area to their
real-world positions.

Three categories of coordinate systems are supported:

- Projected coordinate systems express coordinates as X,Y,h, where X
  normally points east on the plane of the map, and Y point north at the
  point chosen for the origin of the map. The X coordinate is called
  easting; the Y, northing. The h represents height. Projected
  coordinate systems differ in how they represent the curved surface of
  the earth on the flat surface of a map.
- Geographic Coordinate systems express coordinates as lon,lat,h, where
  long (longitude) is the angular distance from a zero meridian, lat
  (latitude) is the angular distance from the equator, and h is height.
- Geocentric coordinate systems express coordinates as defining the
  position of a specific point with respect to the center of the earth.
  These coordinates are Cartesian (X, Y, Z) where the X axis of the
  geocentric system passes through the intersection of the prime
  meridian and the equator, the Y axis passes through intersection of
  the equator with 90 degrees East, and the Z axis corresponds with the
  earth\'s polar axis. The X and Y axes are positive pointing outwards,
  while the Z axis is positive towards the North Pole.

The software interprets horizontal coordinates with reference to a
geodetic datum, which defines precisely the reference ellipsoid and its
position relative to the surface of the earth. The ellipsoid is the
model used to represent the shape of the earth's surface.  The software
interprets vertical coordinates (height values) with reference to a
network of vertical control or other vertical reference frame called the
vertical datum.

Data is displayed according to the coordinate system defined for the
[GeoWorkspace](javascript:toggleInline('130795') "GeoWorkspace"){#h130795
.expandinginlinetemplate target="_self"}[   A file through which you
view geographic data. If you are connected to a read-write warehouse,
you can also place and manipulate data from the GeoWorkspace.]{#d130795
.expandinginline style="display:none"} . You can define a coordinate
system for a GeoWorkspace by selecting **View \> GeoWorkspace Coordinate
System**. The coordinate system you define is saved when you save the
GeoWorkspace.

1.  Select **Home \> Properties and Information \> Coordinate System**
    to open the **[GeoWorkspace Coordinate
    System](geoworkspace_coordinate_system_d.htm "GeoWorkspace Coordinate System Dialog Box"){#h130808
    .jumptemplate target="_self"}** dialog box.

2.  Select the **General** tab.

3.  Select the **Coordinate system type** for your coordinate system:
    **Geographic**, **Projection**, or **Geocentric.**

4.  *For projected coordinate systems only*:  On the **Projection
    Space** tab, select a projection algorithm from the **Projection
    algorithm** drop-down list.

5.  Click **Projection Parameters** to open the **Projection
    Parameters** dialog box.

6.  In the text boxes, type the appropriate parameters, and click
    **OK**. Depending on the projection algorithm you selected, some of
    the text boxes may be read-only.

7.  Optional:  Click the **Geographic Space** tab.

8.  From the **Geodetic datum** drop-down list, select the geodetic
    datum for your coordinate system.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}  The drop-down list
    contains all of the standard (pre-defined) and named (configurable)
    geodetic datums available on the system.  Named horizontal geodetic
    datums are defined in the file *..\\cssruntm\\cfg\\NamedHDatum.ini*.

9.  If you select the **user-defined (non- standard)** geodetic datum,
    you can change the ellipsoid on the **Geographic Space** tab (using
    the **Reference ellipsoid** drop-down list), and if you select the
    user-defined (non-standard) ellipsoid, you can change ellipsoid
    parameters as well.  Click **Ellipsoid Parameters** to open the
    **Reference** **Ellipsoid Parameters** dialog box.

10. Review (or when allowed, edit) the parameters, and click **Cancel**
    (or click **OK** when allowed to edit).

11. On the Geographic Space tab, select the vertical datum from the
    Vertical datum drop-down list, which contains all of the standard
    (pre-defined) vertical datums available on the system.

12. *Optional for the GeoWorkspace coordinate system*:  On the **Storage
    Space** tab, set the horizontal storage unit, vertical storage unit,
    geocentric storage unit, and storage center parameters.  (The
    content of this tab varies depending on the base storage type.  For
    the geographic base storage type, you define the horizontal and
    vertical storage units, but the storage center options are
    longitude, latitude, and height.  For the geocentric base storage
    type, you define the geocentric storage unit and the storage center
    options of X, Y, and Z.)

13. Click **OK** on the **Coordinate System** dialog box.

14. If the **Coordinate System** dialog box was displayed from the
    standalone utility, the **Save Coordinate System File As** dialog
    box appears.

15. From the **Save in** drop-down list, select the appropriate location
    to save the coordinate system file.

16. In the **File name** text box, type the name that you want to give
    to the coordinate system file.

17. Verify that the **Save as type** is set to **Coordinate System
    File**.

18. Click **Save**.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Ellipsoid parameters are preset per geodetic datum and cannot be
  changed unless the geodetic datum and reference ellipsoid are both set
  to **user-defined (non- standard)**.
- Setting the projection algorithm (on the **Projection Space** tab) to
  certain values causes the geodetic datum to be preset and
  unchangeable. For the British National Grid, Budapest Stereographic,
  EOV, the three Hungarian Oblique Cylindric systems, HR_HDKS, both
  Japan Plane Rectangular systems, KKJ, MK_TM, both New Brunswick
  Stereographic systems, New Zealand Map Grid, New Zealand Transverse
  Mercator, RD (Amersfoort), RT 90, SI_TM, State Plane 1927, SWEREF 99,
  both Switzerland LV systems, and the Spherical Mercator for
  Visualization system, the geodetic datum is preset and cannot be
  changed. For the State Plane 1983 projection algorithm, the datum is
  preset to the North American 1983 datum and may be changed only to the
  North American 1983 - HARN datum. For the Gauss-Boaga projection
  algorithm, the datum is preset to the Rome 1940 datum and may be
  changed only to the Monte Mario datum. An exception for these preset
  systems is that a named datum may be used with them provided that its
  base standard datum is the appropriate preset datum.
- Changing the coordinate system type from **Projection** or
  **Geocentric** to **Geographic** resets the horizontal storage unit to
  1 degree and the vertical storage unit to 1 meter.  Changing the
  coordinate system type from **Geographic** or **Geocentric** to
  **Projection** resets the horizontal and vertical storage units to 1
  meter.  Changing the coordinate system type from **Projection** or
  **Geographic** to **Geocentric** resets the geocentric storage unit to
  1 meter.  Each of these changes resets the storage center to (0,0,0).
- Changing the coordinate system type from **Projection** or
  **Geographic** to **Geocentric** resets the vertical datum to
  **Ellipsoid (geometric)**.
- Transformation of coordinates between the GeoWorkspace coordinate
  system and any other, different coordinate system (such as a warehouse
  feature class coordinate system) is controlled by entries in the
  *autodt.ini* configuration file.
- To accurately display raster images, or data from many non-Intergraph
  proprietary formats in a GeoWorkspace, the coordinate system of the
  GeoWorkspace must either match that of the feature data in the
  warehouse or you must define a coordinate system file for the feature
  data so that it can be correctly converted for you. Assigning a
  coordinate system to your source data is the only way to ensure that
  the software understands the source projection of your data.  Data
  servers which use coordinate system files typically specify the
  association of feature name to coordinate system file in their *.ini*
  file.  In some cases these data servers allow the same coordinate
  system file to be shared by all features in the warehouse.  To create
  a coordinate system file (*\*.csf*), you use the **Define Coordinate
  System File** executable that is delivered with the software.  A
  common method to create the *.ini* file is the **Define Warehouse
  Configuration File** utility (from the **Start** menu, **Hexagon
  GeoMedia** tier **\>Define Warehouse Configuration File**).

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [GeoWorkspaces](130793.htm){target="_self"}                           |
|                                                                       |
| [Creating a                                                           |
| GeoWorkspace](creating_a_geoworkspace.htm){target="_self"}            |
|                                                                       |
| [Opening a GeoWorkspace](opening_a_geoworkspace.htm){target="_self"}  |
|                                                                       |
| [Opening a Recently Closed                                            |
| GeoWorkspace](opening_a_recently_closed_geowor.htm){target="_self"}   |
|                                                                       |
| [Saving a GeoWorkspace](saving_a_geoworkspace.htm){target="_self"}    |
|                                                                       |
| [Saving a GeoWorkspace to Another Name, Location, or as a             |
| Template](saving_a_geoworkspace_to_another.htm){target="_self"}       |
|                                                                       |
| [Closing a GeoWorkspace](closing_a_geoworkspace.htm){target="_self"}  |
|                                                                       |
| [Mailing a GeoWorkspace](mailing_a_geoworkspace.htm){target="_self"}  |
|                                                                       |
| [Exiting the Software](exiting_the_software.htm){target="_self"}      |
+-----------------------------------------------------------------------+
