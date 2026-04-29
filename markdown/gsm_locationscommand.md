##### Managing Named Locations {#t129103 .heading5}

The **Locations** command provides a way for you to manage a set of
locations stored to an XML file. This command lets you do the following:

- Display a named location by zooming to it
- Change the properties of a named location
- Delete named locations

To display a named location by zooming to it:

1.  Select **Home \> Locations \> Display Locations \> Locations**, or
    click the **Locations** button on the **[Display
    Locations](gsm_namedlocations_opening.htm#o332946 "Display Location Dockable Control"){#h333531
    .jumptemplate target="_self"}** dockable control to display the
    **[Locations](gsm_locationscommand.htm#o333051 "Locations Dialog Box"){#h333533
    .jumptemplate target="_self"}** dialog box.

2.  Select the appropriate location(s), and then click **Display**.

    The view of the active map window changes to reflect the map center
    and display scale of your selected location.

``` preformatted
```

To change the properties of an existing named location:

1.  Select **Home \> Locations \> Display Locations \> Locations**, or
    click the **Locations** button on the **[Display
    Locations](gsm_namedlocations_opening.htm#o332946 "Display Location Dockable Control"){#h333549
    .jumptemplate target="_self"}** dockable control to display the
    **[Locations](gsm_locationscommand.htm#o333051 "Locations Dialog Box"){#h333550
    .jumptemplate target="_self"}** dialog box.
2.  Select a location, and then click **Properties**.
3.  Type an appropriate unique name, or edit the existing name in the
    **Location name** text box.
4.  Type an appropriate value in the **Display scale** text box.
5.  Select a **Geographic** or a **Projection** coordinate type.
6.  Verify the named locations center point value in the format
    specified by the **Coordinate type** option buttons in the read-only
    **Map center coordinate** text box. Note that the height is not
    shown.
7.  Type or select with the up-and-down arrows a new rotation value for
    the selected location the **Rotation** text box. This text box
    contains values in 15-degree increments from -360 to 360 (where 0 is
    North, and 90 is looking East).
8.  Type or select with the up-and-down arrows a new tilt value for the
    selected location in the **Tilt** text box, which is only displayed
    if the GeoMedia 3D product is installed on your system. This text
    box contains values in 15-degree increments from -90 to +90, where
    -90 is looking down at the earth, 0 is looking at the horizon, and
    +90 is looking straight up.
9.  Click **OK** to save the new properties.

``` preformatted-small
```

To delete a named location:

1.  Select **Home \> Locations \> Display Locations \> Locations**, or
    click the **Locations** button to display the
    **[Locations](gsm_locationscommand.htm#o333051 "Locations Dialog Box"){#h333551
    .jumptemplate target="_self"}** dialog box.

2.  Select the appropriate location(s), and then click **Delete**.

3.  Click **Yes** on the confirmation message to delete the named
    location.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Deleting a location
    from this list does not delete an area from the map.

[]{#o333051}

###### Locations Dialog Box {#t333051 .heading6}

Select **Home \> Locations \> Display Locations \> Locations** or select
the **Locations** button on the **[Display
Locations](gsm_namedlocations_opening.htm#o332946 "Display Location Dockable Control"){#h333552
.jumptemplate target="_self"}** dockable control to open this dialog
box. This dialog box lets you manage a set of locations, which are
stored to an XML file.

### Dialog Box Options {#dialog-box-options .heading3}

**Locations**

Select the appropriate named location from the list of all existing
locations. You can select one or more name locations. Double-clicking on
a location name opens the **[Location
Properties](gsm_locationscommand.htm#o333058 "Location Properties Dialog Box"){#h333553
.jumptemplate target="_self"}** dialog box.

**Display**

Click to changes view of the active map window to reflect the map center
and display scale of the selected location. This button is enabled when
a named location is selected in the list.

**Properties**

Click to open the **[Location
Properties](gsm_locationscommand.htm#o333058 "Location Properties Dialog Box"){#h333554
.jumptemplate target="_self"}** dialog box. This button is enabled when
a named location is selected in the list.

**Delete**

Click to delete the selected named location(s). This button is enabled
with one or more named locations selected in the list.

[]{#o333058}

###### Location Properties Dialog Box {#t333058 .heading6}

Click **Properties** in the
**[Locations](gsm_locationscommand.htm#o333051 "Locations Dialog Box"){#h333555
.jumptemplate target="_self"}** dialog box to display this dialog box.
This dialog box lets you manage the properties of named locations.

### Dialog Box Options {#dialog-box-options-1 .heading3}

**Location Name**

Specifies a name for the selected location. A valid name must be
non-null and unique among the previously defined locations. An error
message is displayed if the name is not valid.

**Display Scale**

Specifies a display scale value for the selected location. A valid scale
is a positive non-zero number. An error message is displayed if the
entered value is not valid.

**Coordinate type**

Select **Geographic** or **Projection** to specify the format used in
the coordinate text box of the map center . This control and the map
center coordinate's control act as a read-only version of the
**Precision Coordinate** dockable control (**Home \> Properties and
Information \> Precision Coordinates**).

**Map center coordinate**

This read-only text box displays the center point of the named locations
in the format specified by the **Coordinate type** option buttons. Note
that the height is not shown.

**Rotation**

Specifies a rotation value for the selected location. The text box is
loaded with values in 15-degree increments from -360 to 360 (where 0 is
North, and 90 is looking East). An error message is displayed if the
entered value is not valid. These values are converted to the angular
unit specified on the **Units and Format** tab of the **GeoWorkspace
Coordinate System** dialog box (**Home \> Properties and Information**
**\> GeoWorkspace Coordinate System**). The actual value will be stored
in degrees.

**Tilt**

Specifies a tilt value for the selected location. This text box is
loaded with values in 15-degree increments from -90 to +90, where -90 is
looking down at the earth, 0 is looking at the horizon, and +90 is
looking straight up. An error message is displayed if the entered value
is not valid. These values will be converted to the angular unit
specified on the **Units and Format** tab of the **GeoWorkspace
Coordinate System** dialog box (**Home \> Properties and Information**
**\> GeoWorkspace Coordinate System**). The actual value will be stored
in degrees.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This text box is only enabled and
displayed if the GeoMedia 3D product is installed on your system.
