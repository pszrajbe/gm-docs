#### Area to Area Tab {#t341805 .heading4}

This tab displays when you select **Toolbox \> Conflation \> Conflation
Rules**, and then select a **Rules connection**, select the **Geometry
rules** tab, and select the **Area to area** tab.  Use it to enter the
values used for linking area geometries to area geometries.

### Tab Options {#tab-options .heading3}

**Zone distance for area**

The amount by which the boundary of an area feature is expanded.  This
expanded boundary is used to locate features that are candidates for
linking.

**Minimum certainty for linking**

A percentage value that determines whether the two candidate features
should be linked.  A value higher than the minimum certainty for linking
outputs the feature into the area linked table; otherwise, it is put in
the area unlinked table.  This is a percentage value from 0 to 100.

**Overlap weights**

The actual and zone weighting factors used to determine if an area
feature is a potential link.  These values must add up to 100 percent.

**Actual**

The weight given to the overlap (intersection) of the Connection 1
feature and candidate Connection 2 feature compared to the Connection 2
feature.  This value is a percentage from 50 to 100 percent.

**Zone**

The weight given to the overlap (intersection) of the zoned (expanded)
Connection 1 feature and candidate Connection 2 feature compared to the
Connection 2 feature.  This is a percentage from 0 to 50 percent.
