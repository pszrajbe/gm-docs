#### Line to Point {#t341829 .heading4}

The logic for the geometry test of linking a Dataset 1 line feature to a
Dataset 2 point feature is to first generate a zone around the line
whether the line is open or closed.  If the point lies inside the zone,
the point is considered for linking.  The distance of the point to the
line is computed for the geometry test.  Since the relationship between
a line and point may be one-to-one or one-to-many, the point in polygon
test was selected instead of a distance to the centroid of the line
test.  The Class and Attribute tests may be used to further refine the
results for the certainty rating.

![](o342501.png){#f342501 .hgdalloutputslinkedgeomediatemplate
height="290" width="488" vspace="0" hspace="0" align="bottom"
border="0"}
