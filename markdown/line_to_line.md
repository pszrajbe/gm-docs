#### Line to Line {#t341827 .heading4}

The geometry test performed during the linear feature comparison is
broken into two categories: *Distance* and *Topological*.  The distance
rating is comprised of results of three tests: *Average Separation*,
*Length in Range*, and *Projection Ratio*.  Average Separation
represents how far apart the two features are.  Length in Range
indicates what fraction of the Secondary feature is within an upper
distance of the Base features.  The Projection Ratio indicates the
relative direction of the two lines with respect to one another.

First, the shortest distance from each vertex on the Secondary feature
to the Base feature is computed.  (This is the perpendicular to a
segment on the Base feature, or the closest vertex.)  This returns the
shortest distance and the projection point where this shortest distance
lands on the Base feature.  The Average Separation is computed by
averaging the distances of those coordinates that are less than the
Upper Limit Distance away from the Base feature.

The Length in Range Ratio represents how much of the Secondary data is
within the upper limit distance zone of the Base feature.  For all
segments of the Secondary feature, if both ends of the segment are in
range (Upper Limit Distance) then it is added to the length_in_range.
 The length ratio is calculated by length_in_range / total_length.

The Projection Ratio represents if the Base and Secondary features point
in the same direction. This ratio was included in order to improve
performance by avoiding expensive trigonometric functions, but still
provide valuable angle relationship information.  The values range from
zero (perpendicular) to one (parallel).  The ratio is computed by
dividing the smaller of the \'Secondary Length in Range\' and the \'Base
Length in Range\' by the larger.

The distance rating generated is based on a weighted average of these
three test results.  The weights are obtained from the parameter
database.  For example, an edge could get a rating of

(0.50 \* Average Separation rating) + (0.30 \* Projection Ratio rating)

\+ (0.20 \* Length in Range rating).

![](o342496.png){#f342496 .hgdalloutputslinkedgeomediatemplate
height="345" width="452" vspace="0" hspace="0" align="bottom"
border="0"}

**Topological Tests for Line to Line Matching**

Once the distance tests have been performed, the best set of
non-overlapping edges is chosen based on their distance rating.  If
these edges form a complete topological path (that is, if they are
connected and traverse from one end of the Base feature to the other),
then this set of edges is given 100 percent of the topological rating
and is chosen for linking.

If they do not form a complete path, then the function determines if it
can obtain a complete path using a Topology "Walk."  Here the goal is
simple; can the software use Secondary edges to traverse from the
beginning to the end of the Base feature?  The walk searches to find the
sequence of Secondary edges that will go from the start to the end of
the Base feature with the highest overall certainty rating.  A
breadth-first search is used to travel along the edges looking for the
best complete path.  A rating is generated for each subpath by computing
a distance-weighted average of the edges' ratings.  When two subpaths
meet at the same node, the one with the better rating is chosen and the
other is discarded.  When all of the edges have been examined, and if a
complete path is discernable, then the edges making up that path are
given 100 percent of the topological rating and they are selected for
linking.  If a complete path is not discernable, then those edges that
were initially selected are used as best matches.  These edges are given
a zero for the topology rating and sent on for linking.
