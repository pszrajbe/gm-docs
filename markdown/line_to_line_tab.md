#### Line to Line Tab {#t341828 .heading4}

This tab displays when you select **Toolbox \> Conflation \> Conflation
Rules**, and then select a **Rules connection** and select the
**Geometry rules** tab.  Use it to enter the values used for linking
linear geometries to linear geometries.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} A closed linear geometry is
treated as an area.

### Tab Options {#tab-options .heading3}

**Zone distance for line**

The size of the zone to use around a linear feature.  This zone is used
to locate features that are candidates for linking.

**Minimum certainty for linking**

Type a percentage value between 0 and 100 that determines whether the
two candidate features should be linked.  A computed certainty value
higher than the minimum certainty for linking outputs the feature into
the linear linked table; otherwise, it is put in the linear unlinked
table.

**Intersection processing**

Select the check box if you want to specify the maximum allowed distance
between the corresponding intersections of Connection 1 and Connection
2, and then type the distance in the **Intersection Tolerance** field.

**Distance rating weights**

The relative weight applied to each of three tests that determine the
distance rating.  Each of these distance rating weight values is a
percentage between 0 and 100.  They must add up to 100 percent.  The
three measures used for the distance test are:

**Average proximity**

Measures how close two linear features are to one another.  This is the
computed average distance between the feature in Connection 1 and the
feature in Connection 2.

**Relative orientation**

Measures the orientation (degree of parallelism) of two linear features
with respect to one another.  This is a computed value between 0
(perpendicular) and 100 (parallel).

**Length in range**

The weight applied to the length in range test.

**Example**

This example shows how different parameter values lead to different
certainty levels in line-to-line linking.

![](o342497.png){#f342497 .hgdalloutputslinkedgeomediatemplate
height="235" width="330" vspace="0" hspace="0" align="bottom"
border="0"}

The two lines shown above are being linked with the following
parameters:

- **Zone Distance** - 20 meters
- **Average Proximity Weight (APW)** - 70%
- **Relative Orientation Weight (ROW)** - 20%
- **Length In Range Weight (LIRW)** - 10%
- **Minimum Certainty** - 70%

The equation for link certainty (LC) is:

LC = (APW x AP + ROW x RO + LIRW x LIR) x 100%

Or, for the example above:

LC = (0.70 x AP + 0.20 x RO + 0.10 x LIR) x 100%

For the example above, the two lines run in the exact same direction, so
we can say the **Relative Orientation** value (RO) is 1.  This is the
maximum value given when two lines have the exact same orientation.  If
the two lines are everywhere 18 meters apart, the **Length in Range**
value is also at its maximum of 1, given the **Zone Distance** is 20.
 The entire \"Link To\" line is within range (20 meters) of the \"Link
From\" line.

The average proximity value (AP) is given by the formula:

AP = 1 - Average Distance / Zone Distance.  Since the average distance
is 18 meters we have AP = 1 - 18/20 or AP = 0.1.  Given these
measurement values, the Link Certainty is given by:

LC = (0.7 x 0.1 + 0.20 x 1.0 + 0.1 x 1.0) x 100% = (0.07+.20+.10) x 100%
= 37%.

This value of 37% does not meet our minimum specified certainty for
linking of 70%; therefore the lines are not linked.

These same two lines may have been linked if the parameters specified by
the user were different.  If you swap the **Length in Range Weight** and
the **Average Proximity Weight** so that you have:

- **Zone Distance** - 20 meters
- **Average Proximity Weight (APW)** - 10%
- **Relative Orientation Weight (ROW)** - 20%
- **Length In Range Weight (LIRW )** - 70%
- **Minimum Certainty** ? 70%

The link certainty is now given by:

LC = (0.1 x AP + 0.20 x RO + 0.70 x LIR) x 100%

These two lines had values for AP = 0.1, RO = 1.0, and LIR = 1.0.

The link certainty is:

LC = (0.1 x 0.1 + 0.20 x 1.0 + 0.7 x 1.0) x 100% = (0.01+0.20 + 0.70) =
91%.

Note the dramatic difference in the link certainty for the two lines
given the change in significance of the **Average proximity** and
**Length in range** values.  For a feature set where you know the \"Link
To\" and \"Link From\" lines are always on top of one another, you might
choose to put more significance on **Average proximity**.  For other
datasets where the \"Link To\" and \"Link From\" lines converge and
diverge within the buffer distance, more significance may need to be put
on **Length in range** in order to achieve the correct link certainty.

You can see where the weights given to the three measurements (AP, RO,
and LIR) may affect the link certainty achieved, given that one
measurement value may be at a maximum (1.0) while another may approach
the minimum of 0.0.  If more significance is put on the measurement with
the minimum value, the minimum link certainty may not be achieved.
