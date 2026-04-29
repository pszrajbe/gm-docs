#### Curvature {#t367272 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Curvature.**

The **Curvature** command is performed on a **Source layer** of
continuous surface data, such as a Digital Elevation Model
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}). It generates a **Result layer** in which the value of
each cell represents surface curvature (change of surface slope with
respect to distance) at that point, either in the downslope (profile) or
across-slope (planform) direction.

### Inputs {#inputs .heading3}

The **Curvature** command takes a **Source layer** of continuous surface
data, such as a DEM. **Source layers** may contain either
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data values. Data units must be defined.
If data units are undefined (that is, the **Data units** field of the
grid layer Information window shows \"None\") appropriate data units can
be assigned using the grid layer
[Information](InformationWindow-Details.htm "Information Window in Edit Window"){#h371355
.jumptemplate target="_self"} window.

### Results {#results .heading3}

**Curvature** produces a **Result layer** in which the value of each
cell gives the rate of change of the surface slope, at that cell.

### Details {#details .heading3}

The **Curvature** command will produce one of two surface curvature
calculations: Surface **Profile** and Surface **Planform**.

![](o367867.png){#f367867 .hgdalloutputslinkedgeomediatemplate
height="196" width="354" vspace="0" hspace="0" align="bottom"
border="0"}

Surface **Profile** defines the shape of the slope in the downslope
direction as a degree of concavity or convexity.

  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------
  ![](o373607.png){#f373607 .hgdalloutputslinkedgeomediatemplate height="357" width="447" vspace="0" hspace="0" align="bottom" border="0"}   ![](o373608.png){#f373608 .hgdalloutputslinkedgeomediatemplate height="357" width="447" vspace="0" hspace="0" align="bottom" border="0"}
  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------

Surface **Planform** defines the shape of the slope in the across slope
direction as a degree of concavity or convexity.

  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------
  ![](o373606.png){#f373606 .hgdalloutputslinkedgeomediatemplate height="357" width="447" vspace="0" hspace="0" align="bottom" border="0"}   ![](o373605.png){#f373605 .hgdalloutputslinkedgeomediatemplate height="357" width="447" vspace="0" hspace="0" align="bottom" border="0"}
  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------

The **Curvature** command is based on the work of Zevenbergen and Thorne
(*Quantitative Analysis of Land Surface Topography*, Earth Surface
Processes and Landforms, vol. 12, 1987). For each cell of the input
layer, curvature is calculated within a 3-cell by 3-cell window (see
below) where the target cell to be calculated is in the center. A
surface is fitted to the nine elevation values, and the gradient and
aspect of the steepest slope through the center cell is determined.
Using this as input, curvature at the center cell is computed as the
rate of change of the slope with respect to distance, either in the
direction of the steepest slope, or transverse to it.

  ---- ---- ----
  Z1   Z2   Z3
  Z4   Z5   Z6
  Z7   Z8   Z9
  ---- ---- ----

Parameters:

d = Source map layer cell resolution magnitude = d

D = ((Z4 + Z6)/2 - Z5)/d^2^

E = ((Z2 + Z8)/2 -- Z5)/d^2^

F = (-Z1 + Z3 + Z7 -- Z9)/4d^2^

G = (-Z4 + Z6)/2d

H = (Z2 -- Z8)/2d

**Profile Curvature** = 100(2(DG^2^ + EH^2^ + FGH)/(G^2^ + H^2^))

**Planform Curvature** = 100(-2(DH^2^ + EG^2^ -- FGH)/(G^2^ + H^2^))

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Local single cell peaks and pits
in the source map layer will result in a  Division by Zero condition
since the terms G and H are both zero. In the case of a single cell peak
or pit, the command returns a value of 0.

When the **Profile curvature** choice is selected, the curvature is
computed in the downslope direction. This is the default choice. Profile
curvature of a terrain surface affects the acceleration and deceleration
of fluid flow over that surface, and hence, erosion and deposition.

When the **Planform curvature** choice is selected, the curvature in the
across-slope direction (at right angles to the downslope direction) is
computed. Planform curvature of a surface influences the convergence and
divergence of fluid flow over that surface.

When **Encode concave profiles with Negative values** is chosen, result
values for concave profiles will be negative. This is the default
choice.

When **Encode concave profiles with Positive values** is chosen, result
values for concave profiles will be positive.

[Curvature Example](curvature-example.htm "Curvature Example"){#h367872
.jumptemplate target="_self"}
