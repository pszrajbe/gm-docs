##### Import a GTOPO30 File {#t367246 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

GTOPO30 is a digital elevation model for the world, developed by USGS.
 It has a 30-arc second resolution (approximately 1km), and is split
into 33 tiles stored in the USGS DEM file format.

To import a GTOPO30 file, follow these steps:

1.  GTOPO data is typically identified by a .**dem** extension.  Rename
    the GTOPO data file so that the extension is .*bin*.

2.  GTOPO data typically includes a projection file.  These files have a
    *.prj* extension.  Open the projection file in Notepad to verify the
    projection information; normally, the projection is Geographic -
    WGS84.

3.  Open the GeoMedia **Define Coordinate System File** utility.

4.  On the **General** tab, set the **Coordinate system type** to
    **Geographic**.

5.  Click the **Geographic Space** tab and verify that the **Geodetic
    datum** is set to **WGS84**.

6.  Save the file as *\<name\>.csf*.

7.  GTOPO data typically includes a tie point file.  These files have a
    .*dmw* extension.  Open the associated .*dmw* file in Notepad.
     Leave it open for reference.

8.  GTOPO data typically includes a header file.  These files have a
    .*hdr* extension.  Open the associated .*hdr* file in Notepad.
     Leave it open for reference.

9.  On the **Grid** tab, in the **Study Area** panel, click **Import**.

10. In the **Import single file** frame, in the **Source file** field,
    type the name of the file from Step 1, i.e. *\<name.bin\>*.

11. In the **Coordinate system file** field, type the name of the file
    from Step 6, that is, *\<name.csf\>*.

12. Click **Next**.

13. On the **BIN Input Data** dialog box, enter the following
    information:

    **Rows** and **Columns** - from the .*hdr* file

    **Size/Format** - from the .*hdr* file

    The next four values: **Header size**, **Line skip**, **Line
    pretrim**, and **Line posttrim** - from the .*hdr* file.

    **No data value** - This is typically **-9999**.

    **Tie point Long. Lat.** - from the .*dmw* file.

    **Cell resolution** - from the .*dmw* file:  **0.000833333
    Degrees**.

14. Click **OK**.

15. Click **Next**.

    *The file is imported.*
