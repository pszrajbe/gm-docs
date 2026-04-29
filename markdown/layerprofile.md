#### Profile {#t367171 .heading4}

On the **Grid** tab, in the **Layer** panel, click **Profile.**

The **Profile** command displays a profile of grid layer data values
along a transect for one or two grid layers. The transect is defined by
the user by drawing it in the GeoMedia map window.

The profile chart can be manipulated, different view options can be
chosen, and the graphical image and the underlying data values of the
profile can be copied to the Clipboard for use in other applications.

### Defining the profile transect {#defining-the-profile-transect .heading3}

The layer profile is made up of data values along a straight line
segment, or a sequence of connected line segments, defined by the user.
To create the profile transect, choose the **Profile** command; the
cursor will appear as a cross-hair. In the GeoMedia map window, click at
the desired starting point. Continue clicking to set each segment end
point. Right click to remove the last end point. Double-click to end the
transect. To cancel the process at any time prior to completing the
transect, press the Esc key.

When the profile transect is completed, the **Profile** dialog box
opens.

### Displaying the layer profile {#displaying-the-layer-profile .heading3}

In the **Profile** dialog box, enter the name of the **Source layer** by
selecting it from the **Layer name** drop-down list. If required, enter
the name of the **Attribute** to be displayed, by choosing from the
**Attribute** drop-down list.

The profile for the selected **Source layer** will display in the chart
area as a red line. The horizontal axis displays the coordinates along
the profile transect. The leftmost coordinate pair is that of the
starting point of the transect, and the rightmost coordinate pair is
that of the final point of the transect. The coordinate pairs for up to
two intermediate points can be displayed, indicated in the display by
vertical dashed lines.

The vertical axis displays the data values along the transect, with
values ranging from the least value found along the transect, to the
greatest.

The profile for an **Additional layer** can be displayed by choosing it
from the drop-down list of the associated **Layer name** field (and
**Attribute**, as appropriate). The **Additional layer** profile is
displayed as a blue line. The scale for the data values of the
**Additional layer** profile is displayed on the right side of the chart
area.

### Display options {#display-options .heading3}

The chart can be panned by right-clicking and dragging. To restore the
chart to its original display, left-click and drag anywhere in the
chart, moving upward and to the left.

A selected portion of the chart can be expanded to fill the entire
display space. Left-click and drag to define the rectangular portion to
be displayed, starting at the upper left-hand corner and ending at the
lower right-hand corner. To restore the chart to its original display,
left-click and drag anywhere in the chart, moving upward and to the
left.

There are three display options available:

- **View**: the **2D** and **3D** radio buttons toggle between a simple,
  two-dimensional line display and a ribbon display with a
  three-dimensional appearance.
- **Region**: when two profiles are displayed, the **Intersection** and
  **Union** radio buttons toggle between a display that includes the
  union of the two layers from which the profiles are taken, and a
  display that shows only the values occurring in the spatial
  intersection of the two layers. When the two layers have the same
  extents, the two options display the same data.
- **Axis format**: when two profiles are displayed, the scale used for
  the data values of the **Source layer** (displayed on the vertical
  scale on the left) and the scale used for the data values of the
  **Additional layer** (displayed on the vertical scale on the right)
  can be different. This is the default **Axis format**. When **Set
  right axis = left axis** is chosen, the profile for the **Source
  layer** and the profile for the **Additional layer** are displayed
  using the same vertical scale.

### Copying profile information {#copying-profile-information .heading3}

Click **Copy data to Clipboard** to copy the locations and data values
of cells along the transect. This data can be pasted, as text, into
other applications.

Click **Copy chart to Clipboard** to copy an image of the chart which
can then be pasted, as an image, into other applications.
