##### Displaying Named Locations {#t129222 .heading5}

The **Display Location** command lets you display a selected named
location in the map window through the **Display Location** dockable
control. Selecting a location switches the view in the map window by
centering on the location and zooming to the predefined display scale.
The selected location is also added to the history of selected
locations. If **Zoom Previous** is run while a GeoWorkspace is open,
nothing will change in the map window when a location is selected.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} In the 3D Map window, the tilt and
direction are also applied.

This control lets you select the named location to display, display the
**Display Location Options** dialog box, and start the **Locations** and
the **Name Location** commands.

To display a location:

1.  Select **Home \> Locations \> Display Locations \> Display
    Location** to display the **[Display
    Location](gsm_namedlocations_opening.htm#o332946 "Display Location Dockable Control"){#h333531
    .jumptemplate target="_self"}** dockable control.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can also
    display a named location through the **Display** button on the
    **[Locations](gsm_locationscommand.htm#o333051 "Locations Dialog Box"){#h333533
    .jumptemplate target="_self"}** dialog box.

2.  Select the appropriate named location from the drop-down list to
    display the location.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If the map view
    extent changes after you select a named location, the specified
    location is cleared. For example, if you use a command such as fit,
    zoom, or pan, this changes the map view extent, and the **Display
    Location** control clears the box.

``` preformatted
```

To use the Display Location Options:

1.  Select the **Display Location Options** button on the control to
    display the **[Display Location
    Options](gsm_namedlocations_opening.htm#o332960 "Display Location Options Dialog Box"){#h333537
    .jumptemplate target="_self"}** dialog box.

2.  Use the **Show this number of recent locations** history up-and-down
    arrows to save 0 to 10 recently selected locations. You can disable
    this feature by setting the value to 0.

3.  Click **Clear History** to clear the history of recently selected
    locations.

4.  The **Locations file** text box contains the location of the XML
    that specifies the predefined locations. Type the path of a
    different **Location file** or click **Browse** to select the file
    to load a different set of named locations, to change the value
    initially shown when the dialog box is displayed, and to clear the
    recent history.

    ![exclamation_point_icon](769380.png){#f769380
    .embeddedgiffiletemplate height="32" width="32" vspace="0"
    hspace="0" align="bottom" border="0"} If you change the **Locations
    file** and make no other changes on the dialog box, you must click
    **OK** to save the change because you will not be notified to do so,
    and all changes will be lost.

5.  Click **OK** to store the modified settings and to dismiss the
    **Options** dialog box, or click **Cancel** to dismiss the dialog
    box without saving any changes.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If the filename
    does not exist, a new empty locations file will be created.

[]{#o332946}

###### Display Location Dockable Control {#t332946 .heading6}

Select **Home \> Locations \> Display Locations \> Display Location** to
open this dockable control. This control lets display a selected named
location in the map window. This control also lets you display the
**Display Location Options** dialog box, and start the **Locations** and
the **Name Location** commands.

### Dockable Control Options {#dockable-control-options .heading3}

**Display Location**

Select a named location from the drop-down list to display the location.
The active map window is updated to center the location and zoom to the
predefined display scale. In the 3D Map window, the tilt and direction
are also applied. The selected location is then saved to the recently
saved locations list.

The drop-down list contains three groups, namely **Recent Locations**,
**Map Windows** and **Locations**. The number of locations is indicated
in each group. The groups can be expanded or collapsed. The top-most
group, **Recent Locations**, contains the most recently selected named
locations (most recent on top). The second group, **Map Windows**,
contains a list of current map windows (active map window is parsed
out), and the last group, **Locations**, contains the user-defined
locations. The entries of the last two groups are listed alphabetically.

If the map window extent changes after selecting a named location, the
specified location in the list is cleared. For example, if you use a
window navigation command (fit, zoom, or pan), this changes the map
window extent, and the control will clear its list. If you select a map
window named location, that entry is not added to the recently saved
locations, and the list is immediately cleared.

**Display Location Options**

Select this button to display the **Display Location Options** dialog
box.

**Locations**

Select this button to start the **Locations** command.

**Name Location**

Select this button to start the **Name Location** command.

![light_bulb_icon](light_bulb_icon.png){#f769381_4
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **Locations** and **Name
Location** buttons are not enabled if there is no open warehouse
connection.

[]{#o332960}

###### Display Location Options Dialog Box {#t332960 .heading6}

Select the **Display Location Options** button on the **Display
Location** dockable control to open this dialog box. This dialog box
lets you show the number of recent locations, clear the location
history, and select a locations file.

### Dialog Box Options {#dialog-box-options .heading3}

**Show this number of recent locations**

Saves 0-10 recently selected locations in the recent list. The default
setting is to save 5 recently selected locations. You can disable this
feature by setting the value to 0.

**Clear History**

Click to clear the history of recently selected locations.

**Locations file**

Contains the location of the XML file that specifies the predefined
locations. These locations are loaded from the file when the control is
initialized. The default file name is *locations.xml* in the path
specified by the GeoWorkspace locations value in ![Application
button](o441016.png){#f441016 .hgdalloutputslinkedgeomediatemplate
height="24" width="45" vspace="0" hspace="0" align="bottom" border="0"}
**\> Options**. Once this is changed, the new value is stored as a user
preference. Use **Browse** button to load a different set of named
locations and change the value initially shown when the **Display
Location Options** dialog box is displayed.

**Browse**

Click to display the standard file selection dialog box to select a file
with a different set of named locations to be loaded and to clear the
recent history.
