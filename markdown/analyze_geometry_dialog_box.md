## Analyze Geometry Dialog Box {#t131725 .heading2}

Select **Analysis \> Analytical \> Analyze Geometry** to open the
**Analyze Geometry** dialog box. Use this dialog box to specify the
statistics to be generated for a selected feature class or query.

### Dialog Box Options {#dialog-box-options .heading3}

**Features to analyze**

Specify the feature class or query for which statistics will be
calculated. (The available options vary depending on the feature class
type chosen.)

**Analysis options**

A list of the statistics that can be calculated for the selected feature
class or query.  For all statistics, if the feature class or query
already has a field with a default name, a new unique field name is
generated (for example, Area01).

**Area**

Specify to calculate the area for each instance of the selected feature
class or query with an area geometry. The value is stored in a new field
in the output query set called *Area*.  If the input data contains
compound feature classes, the area is calculated only for those features
with an area geometry. If the feature is a collection containing area
and line or point geometries, the area is still calculated for the area
geometry, while the other geometries are ignored. If the input data is a
point geometry, analysis is not available unless the point geometry is
from a compound feature class.

**Perimeter**

Specify to calculate the perimeter for each instance of the selected
feature class or query with an area geometry. The value is stored in a
new field in the output query set called *Perimeter*.  If the input data
contains compound feature classes, the perimeter is calculated only for
those features with an area geometry. If the feature is a collection
containing area and line or point geometries, the perimeter is still
calculated for the area geometry, while the other geometries are
ignored. If the input data is a linear or point geometry, this option is
ignored.

**Area/Perimeter_2**

Specify to calculate the area/perimeter_2 ratio for each instance of the
selected feature class or query with an area geometry. The value is
stored in a new field in the output query set called
*AreaPerimeterRatio*.  If the input data contains compound feature
classes, the statistic is calculated only for those features with an
area geometry.  The statistic is not calculated for disjoint area
geometries.  If the feature is a collection containing area and line or
point geometries, the statistic is still calculated for the area
geometry, while the other geometries are ignored. If the input data is a
linear geometry, this option is ignored.

**Length**

Specify to calculate the length for each instance of the selected
feature class or query with a linear geometry. The value is stored in a
new field in the output query set called *Length*.  If the input data
contains compound feature classes, the length is calculated only for
those features with a linear geometry. If the feature is a collection
containing line and area or point geometries, the length is still
calculated for the linear geometry, while the other geometries are
ignored. If the input data is an area or point geometry, this option is
ignored.

**Azimuth**

Specify to calculate the azimuth for each feature with a linear geometry
and to store the value in a field called *Azimuth*.  The azimuth is
calculated only for linear features and for compound lines that have
exactly two points.

**Bearing**

Specify to calculate the bearing for each feature with a linear geometry
and to store the value in a field called *Bearing*.  The bearing is
calculated only for linear features and for compound lines that have
exactly two points..

**Geographic Coordinate**

Specify to output the geographic coordinate for each feature with a
point or text geometry and to store the values in two fields called
*GeographicFirstCoord* and *GeographicSecondCoord*. The geographic
coordinate is output only for point and text features.

**Projection Coordinate**

Specify to output the projection coordinate for each feature with a
point or text geometry and to store the values in two fields called
*ProjectionFirstCoord* and *ProjectionSecondCord*. The projection
coordinate is output only for point and text features.

**Height**

Specify to calculate the height for each feature with a point geometry
and to store the values in a field called *Height*.  The height is
calculated only for point and text features.

**Units and Formats**

Select to open the **Units and Formats ([Units and Formats Tab in
GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **Coordinate System** dialog
box. Use this option to specify the units in which the values will be
calculated, how the output values will be formatted, and how Earth
curvature is accounted for in measurements and coordinate calculations.
The setting on this dialog box will be remembered for the current query,
and will not change the default setting on the **Coordinate System**
dialog box or affect other queries.

![](17665.gif){#f17665 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} Existing queries
created by this command in versions of the software previous to GeoMedia
4.0 are computed in the feature class coordinate system, while any new
queries created in GeoMedia 4.0 and higher are computed in the
GeoWorkspace coordinate system.

**Output results as query**

Allows you to store the results of the calculation by creating a new
query or appending to an existing query.

**Query name**

Accept the default query name, or enter a new name.

**Description**

Enter a description for the new query, or edit an existing description.
(Optional)

**Display results in map window**

Select to display the results of the calculation in a map window.

**Map window name**

Accept the existing map window, or enter a new map window name.

**Style**

Select to open the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box and to specify a new display
style for the calculation results.

**Display results in data window**

Select to display the statistics in a data window.

**Data Window name**

Accept the existing data window, or enter a new data window name.
