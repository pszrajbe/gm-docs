##### Measuring Angles {#t131656 .heading5}

The **Measure Angle** command measures the angle between any two
selected linear or area geometry segments (**Segment Mode** is the
default), or between any two imaginary line segments designated by four
points placed in the map window (**Four Point Mode**).  You can choose
either mode from the **Measure Angle** right-click menu, which also
contains the **Copy To Clipboard** and **Exit** options.  Measurements
are displayed directly in the map window in the default unit and format
designated for the GeoWorkspace.  Once the measurement has been
calculated, you can copy the angle value, in text format, to the
clipboard through the **Copy to Clipboard** command on the right-click
menu, or by using the \<Ctrl\>+C accelerator key. This command is
available for features from both read-write and read-only connections.
 The command also identifies both parallel and collinear lines.

Measuring an angle with the **Segment Mode** requires you to define two
line segment portions (of a linear or area feature) as input.  If the
identified lines do not intersect, an intersection point is computed to
serve as the vertex of the measured angle.  The selected line segments
are extended as required to show point intersection.  As you move the
mouse, the measured angle value is displayed as a dynamic text at the
midpoint of a dynamic arc showing the angle value.  The command responds
to the mouse move and calculates the appropriate angle measurements.  As
you hover the mouse beyond the calculated intersection point, the
selected line segment portions are extended appropriately, and the
corresponding supplementary/vertical angle measurement is shown in the
dynamics.  Nothing is displayed when you place the mouse on the
intersection point of the two line segments.

Measuring an angle with the **Four Point Mode** requires you to define
the starting point and the end point of two line segments between which
the angle is to be determined.  These two pairs of points can be points
on existing features or points selected by clicking anywhere in the map
window.  You can select the points within a pair in any order.  The line
segments created by joining these two pairs of points are then extended
to intersect at a vertex point.

The angle between the two lines is shown dynamically.  As you move the
mouse, the measured angle value is displayed as a dynamic text at the
midpoint of a dynamic arc showing the angle value.  The command responds
to mouse moves and calculates the appropriate angle measurements.  As
you hover the mouse beyond the calculated intersection point, the
selected line segment portions are extended appropriately, and the
corresponding supplementary/vertical angle measurement is shown in the
dynamics.  If the intersection point is off the map window, the command
attempts to show the dynamics (that is, angle value and arc).  The
command honors the auto pan option so that by placing the mouse on the
boundary of the active map window, you can adjust the map window extent
to see the dynamics and calculated intersection point.

To Measure an Angle with the Segment Mode

1.  Select **Home \> Measure \> Measure Distance \> Measure Angle**
    (GeoMedia Professional) and **Home \> Measure \> Measure Angle**
    (GeoMedia Advantage, GeoMedia Essentials, and GeoMedia Viewer).

2.  Select the first line segment by clicking on a linear or area
    feature.

3.  Select the second line segment.

    The two selected line segments are extended as required to show the
    point of intersection.

###  {#section .heading3}

To Measure an Angle with the Four Point Mode

1.  Select **Home \> Measure \> Measure Distance \> Measure Angle**
    (GeoMedia Professional) and **Home \> Measure \> Measure Angle**
    (GeoMedia Advantage and GeoMedia Essentials).

2.  Using **Measure Angle** on the right-click menu, change the input
    selection to **Four Point Mode**.

3.  Select the start point of the first line segment; then select the
    end point of the first line segment.

4.  Select the start point of the second line segment; then select the
    end point of the second line segment.

    The line segments created by joining these two pairs of points are
    then extended to intersect at a vertex point.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Measuring](131655.htm){target="_self"}                               |
|                                                                       |
| [Measuring in a Map                                                   |
| Window](measuring_distance_in_a_map_wind.htm){target="_self"}         |
+-----------------------------------------------------------------------+
