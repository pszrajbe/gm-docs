#### Ordinary Kriging {#t367104 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Interpolation \>
Ordinary Kriging.**

**Ordinary Kriging** is a regression-based
[interpolation](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} method that predicts unknown values from
irregularly-spaced known values. It was originally developed to reveal
underlying trends in
[stratigraphy](glossary.htm#o369007 "Stratigraphy"){#h372619
.jumptemplate target="_self"}.

### Inputs {#inputs .heading3}

**Ordinary Kriging** uses a **Source layer** of incomplete data.
**Ordinary Kriging** works best with very sparse data. The optional
**Mask** layer should contain non-VOID values in those cells where
values are to be interpolated.

### Results {#results .heading3}

**Ordinary Kriging** generates a **Result layer** of continuous data
values.

### Details {#details .heading3}

The **[Output
Precision](outputprecision.htm "Output Precision"){#h367534
.jumptemplate target="_self"}** field and drop-down list is used to
specify the precision and data units of the values to be interpolated.
The units of measure specified will be the data units of the output map
layer. If a decimal point is used, the data of the resulting map layer
will be of type floating point. For example, for floating point results
to be within 1cm, specify 0.01m or 1.0cm. For fixed point results to be
within 1cm, specify 1cm.

Use the **Mask Map** drop-down list to specify a map layer that
restricts the interpolation to the cells in the mask map layer that have
a non-void value. All cells that have the value \"VOID\" in the mask map
will not be included in the interpolation.

Choose the **Spherical** equation to estimate the variogram for a
complexly varying data surface or the **Exponential** equation to
estimate the variogram for a smoothly varying data surface.

The **Range** field is used to define how close a known point must be to
the point to be predicted to be included in the construction of the
surface. The **Range** value defines the Neighborhood of the target
cell. You must know the nature of the data being mapped to correctly
specify a **Range** value; however, in general, the larger the **Range**
value, the smoother results but the greater the dependence on values far
away from the target cell. The default **Range** value is the greater of
the number of rows or number of columns.

Given a data set of discrete points (for example, sample data rather
than whole population data), the **Ordinary Kriging** command finds a
function that best represents the surface between the points. With this
information, the command predicts unknown data values based on known
data values. In other words, the **Ordinary Kriging** command predicts
the whole population from the sample set, creating a continuous data set
from a sparse data set.

**Ordinary Kriging** takes into account the interdependency of samples
close to each other while allowing for a certain independence of the
sample points. The **Ordinary Kriging** method is based on the
structural characteristics and behavior of spatially-located data.
Samples taken closer together are expected to be more alike than samples
taken farther apart because points that are close together tend to be
strongly correlated, whereas points that are far apart tend not to be
correlated.

The weights applied to the known values are obtained from a system of
linear equations in which the coefficients are the values of
[variogram](glossary.htm#o369011 "Variogram"){#h370787 .jumptemplate
target="_self"} or covariance functions. The functions calculate the
correlation between known points or known and unknown points. To obtain
the function, the variance error must be minimized. The variogram yields
the size of the zone of influence, the isotropic nature of the variable,
and the continuity of the variable through space. Determine the
**Range** value from the variogram. The default range is the length of
the grid layer.

It is important to be acquainted with the behavior and smoothness of the
data before using this command. Be aware that data interpolation leads
to the potential for error since the interpolated values may not reflect
the true values.

It is critical that the user have knowledge of the nature of the data to
be estimated and the strengths and weaknesses of the **Ordinary
Kriging** method. If the user does not have this knowledge, it is best
to contact a geostatistician or a professional trained in the field
related to the data to be analyzed before using the results of the
**Ordinary Kriging** command in critical applications. (An excellent
review of the Krige method can be found in Myer, D.E., 1991,
*Interpolation and estimation with spatially located data*, Chemometrics
and Intelligent Laboratory Systems, 11, pp. 209-228, and in
Bonham-Carter, G.F., 1994, *Geographic Information Systems for
Geoscientists: Modelling with GIS*, Pergamon/Elsevier Science Inc.)

The choice of interpolation method is dependent on the nature of the
data. Before using **Ordinary Kriging**, consider the applicability of
the **[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}** command or the **[IDW](idw-details.htm "IDW"){#h367452
.jumptemplate target="_self"}** command to the data set to be
interpolated.

Use the **Ordinary Kriging** command if there is a high degree of
confidence in the exactness of the original data. For data of low
confidence, use the **IDW** command followed by the
**[Smooth](smooth-details.htm "Smooth"){#h367546 .jumptemplate
target="_self"}** command to smooth the results. Use **Ordinary
Kriging** when there is a finite range at which a point no longer has
any influence over the values of the unknown points; that is, when the
influence of any point is not a function of distance but rather a
function of the complexity/smoothness of the surface. The degree of
smoothness of the data is important to the choice. This implies that the
user must have knowledge of the behavior of the surface being modeled

Use the **Ordinary Kriging** command on grid layers of sparse data
points (\<1000) to create a continuous data set. Often continuously
varying data such as soil type, population density, or topography is
collected as a set of discontinuous, unevenly-spaced data points. The
non-data cells in the **Source layer** should be assigned the value
VOID. For contour data or incomplete data sets, such as remote sensing
images with data gaps, use **Spline** or **IDW**. The optional **Mask**
layer should contain non-VOID values in those cells where values are to
be interpolated.

[Ordinary Kriging
Example](ordinarykriging-example.htm "Ordinary Kriging Example"){#h367552
.jumptemplate target="_self"}

[Ordinary Kriging
Troubleshooting](ordinarykriging-errors.htm "Ordinary Kriging Troubleshooting"){#h367553
.jumptemplate target="_self"}
