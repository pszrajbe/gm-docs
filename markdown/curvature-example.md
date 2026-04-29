##### Curvature Example {#t367273 .heading5}

The **Curvature** command computes either the profile curvature or the
planform curvature of a surface. Surface curvature affects many terrain
processes. It is used in evaluating slope stability, the movement of
water over a surface, as part of soil erosion equations and non-point
source pollution models, and in predicting snow and water accumulation.
In particular, profile curvature affects the acceleration and
deceleration, and planform curvature the convergence and divergence, of
fluid flow over a surface.

### Computing the Profile Curvature of a Surface {#computing-the-profile-curvature-of-a-surface .heading3}

The **Curvature** operation requires as input a source layer of
continuous data values. This example uses a DEM (Digital Elevation
Model) of part of the northern slope of Mt. Saint Helens. The legend
values of this DEM have been grouped to better visualize the surface
structure and has been colored from blue (lowest) to yellow (highest).
It is evident that the terrain in the lower left of the map is gently
sloping to the northwest. A deep value incises the top right quadrant of
the map. It is cut by numerous streams, gullies, and rills which will be
revealed by the results of the **Curvature** command.

![](o367873.png){#f367873 .hgdalloutputslinkedgeomediatemplate
height="323" width="429" vspace="0" hspace="0" align="bottom"
border="0"}

The default settings for the **Curvature** command is **Profile**
(curvature computed in the downslope direction) **Encode concave
profiles with negative values** (concavities have negative values and
convexities have positive values). Below is the result of the
**Curvature** command run with default settings. This layer has been
recolored such that \"0\" curvature is colored white. Increasingly
negative values (increasingly more concave cells) are colored with a
white to blue color sequence so that the most concave cells are the most
intense blue. Increasingly positive values (increasingly more convex
cells) are colored with a white to red color sequence so that the most
convex cells are the most intense red.

All negative values indicate cells in which the curvature in the
direction of the downward slope is concave upwards. The more negative
the value, the more concave the slope and the more positive the value,
the more convex the slope. In a very general sense, the very red areas
are peaks or ridges, and the very blue areas are pits or trenches.

![](o367874.png){#f367874 .hgdalloutputslinkedgeomediatemplate
height="322" width="417" vspace="0" hspace="0" align="bottom"
border="0"}

The **Profile** (curvature computed in the downslope direction) setting
can also be run with the **Encode concave profiles with positive
values** (concavities have positive values and convexities have negative
values). Below is the result of the **Curvature** command run with these
settings. This layer has been recolored such that \"0\" curvature is
colored white. Increasingly negative values (increasingly more convex
cells) are colored with a white to blue color sequence so that the most
convex cells are the most intense blue. Increasingly positive values
(increasingly more concave cells) are colored with a white to red color
sequence so that the most concave cells are the most intense red.

All negative values indicate cells in which the curvature in the
direction of the downward slope is convex upwards. The more negative the
value, the more convex the slope and the more positive the value, the
more concave the slope. In a very general sense, the very blue areas are
peaks or ridges, and the very red areas are pits or trenches.

![](o367875.png){#f367875 .hgdalloutputslinkedgeomediatemplate
height="322" width="410" vspace="0" hspace="0" align="bottom"
border="0"}

### Computing the Planform Curvature of a Surface {#computing-the-planform-curvature-of-a-surface .heading3}

When the **Curvature** operation is run on the same **Source layer**
with the **Planform** option, the result layer gives curvature computed
at right angles to the downslope direction.

The default settings for the **Curvature** command is **Encode concave
profiles with negative values** (concavities have negative values and
convexities have positive values). Below is the result of the
**Curvature** command run with these settings. This layer has been
recolored such that \"0\" curvature is colored white. Increasingly
negative values (increasingly more concave cells) are colored with a
white to blue color sequence so that the most concave cells are the most
intense blue. Increasingly positive values (increasingly more convex
cells) are colored with a white to red color sequence so that the most
convex cells are the most intense red.

All negative values indicate cells in which the curvature across the
slope is concave. The more negative the value, the more concave the
plane and the more positive the value, the more convex the plane. In a
very general sense, the very red areas are ridges, and the very blue
areas are gulleys.

![](o367876.png){#f367876 .hgdalloutputslinkedgeomediatemplate
height="322" width="415" vspace="0" hspace="0" align="bottom"
border="0"}

**Planform** curvature can also be computed with the **Encode concave
profiles with positive values** option (concavities have positive values
and convexities have negative values). Below is the result of the
**Curvature** command run with these settings. This layer has been
recolored such that \"0\" curvature is colored white. Increasingly
negative values (increasingly more convex cells) are colored with a
white to blue color sequence so that the most convex cells are the most
intense blue. Increasingly positive values (increasingly more concave
cells) are colored with a white to red color sequence so that the most
concave cells are the most intense red.

All negative values indicate cells in which the curvature across the
slope is convex. The more negative the value, the more convex the plane
and the more positive the value, the more concave the plane. In a very
general sense, the very blue areas are ridges, and the very red areas
are gulleys.

![](o367877.png){#f367877 .hgdalloutputslinkedgeomediatemplate
height="320" width="416" vspace="0" hspace="0" align="bottom"
border="0"}

[Curvature](curvature-details.htm "Curvature"){#h367878 .jumptemplate
target="_self"}
