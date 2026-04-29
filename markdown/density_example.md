##### Density Example {#t367095 .heading5}

### Using the Density Interpolation Command to Calculate the Number of Injuries due to Car Accidents per Square Kilometer {#using-the-density-interpolation-command-to-calculate-the-number-of-injuries-due-to-car-accidents-per-square-kilometer .heading3}

Continuous surface maps use a method to aggregate points within a
specified search radius to create a smooth surface that represents the
density of events across the area. Kernel density estimation is a
particularly useful method, as it helps meet a number of aims of
creating hotspot maps. This method helps to more precisely identify the
location, the spatial extent and intensity of hotspots; it is visually
attractive; and it helps to invoke further investigation and exploration
of the reason why there is concentration in some areas.

A transportation department wants to reduce the high crash locations
within a city. To accomplish this, they need to determine the high crash
locations, and then use this information to target and deploy
remediation efforts.

1.  Use GeoMedia Desktop to display the Pedestrian crash locations
    thematically by number of injuries.

    ![](o367531.png){#f367531 .hgdalloutputslinkedgeomediatemplate
    height="285" width="522" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Invoke the **Density** command.

3.  Set the Point feature drop-down list to the feature class that
    contains the Pedestrian Crash Locations.

4.  Set the Intensity attribute drop-down list to the attribute that
    contains the number of injuries for each location.

5.  Leave the Weight attribute drop-down list alone (i.e. \<None\>).

6.  Set the Use mask feature to unchecked.

7.  Set the Kernel drop-off shape to Quartic.

8.  Click the Fixed bandwidth tab to enable it.

9.  Enter 10 into the k= text box.

10. Click **Calculate** to calculate a bandwidth value for the input
    layer.  

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The Size text box
    will update to reflect the new bandwidth value.

11. Set the Normalization drop-down list to Density.

12. Leave the rest of the options as defaults.

13. Click **OK** to execute the command.

14. When the command completes, move the resulting legend entry to the
    bottom of the legend.

    ![](o367532.png){#f367532 .hgdalloutputslinkedgeomediatemplate
    height="286" width="524" vspace="0" hspace="0" align="bottom"
    border="0"}

15. Use the Grid Analysis Legend facilities to apply a color ramp from
    light blue to dark red (counterclockwise) to the resulting map
    layer.

    ![](o367533.png){#f367533 .hgdalloutputslinkedgeomediatemplate
    height="287" width="524" vspace="0" hspace="0" align="bottom"
    border="0"}
