#### Area to Line {#t341806 .heading4}

The geometry test for area to line is simpler than the one used to test
for line to area. No centerline is generated for the area, and only a
zone is generated around it.  If all of the line (every vertex) lies
inside the zone then the line is considered inside the area. A
percentage is calculated for the amount of line inside the zone. If this
percentage is less than the minimum percent inside zone, then the
feature fails to be considered inside the zone of the area, and
therefore the area as well. This algorithm was designed to let a portion
of the line "stick-out" of the area, but still link.

![](o342458.png){#f342458 .hgdalloutputslinkedgeomediatemplate
height="200" width="502" vspace="0" hspace="0" align="bottom"
border="0"}

A difference between this design and the Line-Area design is that the
whole line is treated as a single entity instead of a sequence of edges.
 The function determines if enough of the secondary linear feature (as a
whole) is inside a zone around the base area feature, then links
accordingly, and gives the pair a 100 percent geometry rating. If the
percent of the line that lies inside the zone is less than the minimum
allowed, the geometry rating becomes 0 percent.
