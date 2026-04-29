#### Defining or Editing a Coordinate System File {#t285392 .heading4}

*Defining a Coordinate System File*

1.  Run the **Define Coordinate System File** utility (**Start \>
    Program Files \>** {product name} **\> Utilities** **\> Define
    Coordinate System File**).

2.  Select the **General** tab.

3.  Select the **Coordinate system type** for your coordinate system:
    **Geographic**, **Projection**, or **Geocentric**.

4.  *For projected coordinate systems only:*  On the **Projection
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
    vspace="0" hspace="0" align="bottom" border="0"} The drop-down list
    contains all of the standard (pre-defined) and named (configurable)
    geodetic datums available on the system.  Named horizontal geodetic
    datums are defined in the file *C:\\Program Files
    (x86)\\Hexagon\\GeoMedia
    Professional\\Program\\PrivateAssemblies\\Config\\NamedHDatum.ini*.

9.  If you select the **user-defined (non- standard)** geodetic datum,
    you can change the ellipsoid on the **Geographic Space** tab (using
    the **Reference ellipsoid** drop-down list), and if you select the
    user-defined (non-standard) ellipsoid, you can change ellipsoid
    parameters as well.  Click **Ellipsoid Parameters** to open the
    **Reference Ellipsoid Parameters** dialog box.

10. Review (or when allowed, edit) the parameters, and click **Cancel**
    (or click **OK** when allowed to edit).

11. Optional:  On the **Geographic Space** tab, select the vertical
    datum from the **Vertical datum** drop-down list.

12. *For a coordinate system that describes a physical storage (such as
    a warehouse feature class or the model space of imagery):* On the
    **Storage Space** tab, set the horizontal storage unit, vertical
    storage unit, geocentric storage unit, and storage center
    parameters.  (The content of this tab varies depending on the base
    storage type.  For the geographic base storage type, you define the
    horizontal and vertical storage units, but the storage center
    options are longitude, latitude, and height.  For the geocentric
    base storage type, you define the geocentric storage unit and the
    storage center options of X, Y, and Z.)

13. Click **OK** on the **Define Coordinate System File** dialog box.

14. The **Save Coordinate System File As** dialog box appears.

15. From the **Save in** drop-down list, select the appropriate location
    to save the coordinate system file.

16. In the **File name** text box, type the name that you want to give
    to the coordinate system file.

17. Verify that the **Save as type** is set to Coordinate System File.

18. Click **Save**.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Ellipsoid parameters are preset per geodetic datum and cannot be
  changed unless the geodetic datum and reference ellipsoid are both set
  to **user-defined (non- standard)**.
- Setting the projection algorithm (on the **Projection Space** tab) to
  certain values causes the geodetic datum to be preset and
  unchangeable. For the ARC (Equal Arc-second Raster Chart/Map), British
  National Grid, Budapest Stereographic, EOV, the three Hungarian
  Oblique Cylindric systems, HR_HDKS, both Japan Plane Rectangular
  systems, KKJ, MK_TM, the New Brunswick Stereographic (ATS77) system,
  New Zealand Map Grid, New Zealand Transverse Mercator, RC Jubail Plant
  Grid, RD (Amersfoort), RT 90, SI_TM, Spherical Mercator for
  Visualization, State Plane 1927, SWEREF 99, and both Switzerland LV
  systems, the geodetic datum is preset and cannot be changed. For the
  State Plane 1983 projection algorithm, the datum is preset to the
  North American 1983 datum and may be changed only to the North
  American 1983 - HARN datum, to the NAD83(NSRS2007) datum, or to the
  NAD83(NSRS 2011) datum. For the New Brunswick Stereographic (NAD83)
  system, the datum is preset to the North American 1983 datum and may
  be changed only to the NAD83(CSRS) datum. For the Gauss-Boaga
  projection algorithm, the datum is preset to the Rome 1940 datum and
  may be changed only to the Monte Mario datum. An exception for these
  preset systems is that a named datum may be used with them provided
  that its base standard datum is the appropriate preset datum.
- Setting the projection algorithm (on the Projection Space tab) to RC
  Jubail Plant Grid also causes the vertical datum to be preset and
  unchangeable.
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
  Ellipsoid (geometric).

*Editing a Coordinate System File*

To edit an existing *.csf* file, double click the filename. This opens
the **Define Coordinate System File** dialog box. Make changes to the
file as appropriate and save it. You can also open an existing *.csf*
file within the Define Coordinate System File utility by clicking
**Load** to display the **Load Coordinate System From File** dialog box.

+--------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                             |
|                                                                                      |
| [Working with Coordinate Systems](285428.htm){target="_self"}                        |
|                                                                                      |
| [Geodetic Information](GeodeticInformation-CSS.htm){target="_self"}                  |
|                                                                                      |
| [Storage Units](286298.htm){target="_self"}                                          |
|                                                                                      |
| [Default Values](286299.htm){target="_self"}                                         |
|                                                                                      |
| [Creating Coordinate-System Files from Design                                        |
| Files](CreatingCoordinate-SystemFilesfromDesignFiles(GMP,GM).htm){target="_self"}    |
|                                                                                      |
| [Configuring for Datum                                                               |
| Transformations](ConfiguringforDatumTransformations(GMP,GM,GMV).htm){target="_self"} |
+--------------------------------------------------------------------------------------+
