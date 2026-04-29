###### Additional Examples {#t183111 .heading6}

This section contains various examples of how you can use **Functional
Attributes**.  You can find additional examples
at [http://community.hexagongeospatial.com/](http://community.hexagongeospatial.com/){.jumptonewwindow
target="_blank"}.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Regional system settings can be
used to customize decimal and list separator characters. If the decimal
point character is different from a dot (period) \<.\>, GeoMedia will
recognize the user-specified character as the decimal point. However,
Microsoft Windows parsing recognizes the dot character as a fallback for
a decimal point, in addition to the user-specified character. Thus you
cannot use the dot (period) as a list separator.

### Calculate Latitude in Degrees:Minutes:Seconds (DD:MM:SS) {#calculate-latitude-in-degreesminutesseconds-ddmmss .heading3}

**Description:**

This example first calculates the Y value in radians and then formats
radians to the desired DD:MM:SS format with an expressed precision of
three decimal seconds.

**Syntax:**

FORMATMEAS(Y(Geometry, TrueMeas, Radian), FormatType.Angle,
DegreesMinutesSeconds, Precision)

**Return Type:**  Text

**Elements:**

Geometry:  The geometry field for which you want to return the X
coordinate in DD:MM:SS.

Precision:  The precision of decimal seconds.

**Examples:**

FORMATMEAS(Y(Input.Geometry, TrueMeas, Radian), FormatType.Angle,
DegreesMinutesSeconds, 3)

**Remarks:**

The coordinate returned will be based on the feature class coordinate
system and NOT the GeoWorkspace coordinate system.

The coordinate is returned only for PointGeometry,
OrientedPointGeometry, and TextPointGeometry.  For other geometries,
this function returns a NULL value.

### Calculate Northing or Latitude by Using the "Y" Function {#calculate-northing-or-latitude-by-using-the-y-function .heading3}

**Description:**

The Y function returns the Y coordinate (northing or latitude) of the
geometry.

**Syntax**

Y(Geometry, MeasType, UnitOfMeasure)

**Return Type:**  Double

**Elements**

Geometry:  The geometry field for which you want to return the Y
coordinate.

MeasType:  The active reference space (TrueMeas or ProjectedMeas) used
for performing measurements.

UnitOfMeasure:  The angular (if MeasType is TrueMes) or linear (if
MeasType is ProjectedMeas) unit in which the geometry is to be measured.

**Examples**

To calculate the projected value of Y:

Y(Input.Geometry, ProjectedMeas, Meter)

To calculate latitude in Degrees:

Y(Input.Geometry, TrueMeas, Degree)

**Remarks**

The coordinate is returned only for PointGeometry,
OrientedPointGeometry, and TextPointGeometry.  For other geometries,
this function returns a NULL value.

If the geometry is not defined (NULL value), the NULL value is returned.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When using the X or Y functions
with the Unit of Measure set to DegreesMinutesSeconds, the output will
be seconds expressed to double precision.  For example, X
(Input.Geometry, TrueMeas, DegreesMinutesSeconds) outputs
seconds.nnnnnn.  The same holds true for the format.

### Calculate Longitude in Degrees:Minutes:Seconds (DD:MM:SS) {#calculate-longitude-in-degreesminutesseconds-ddmmss .heading3}

**Description:**

This example first calculates the X value in radians and then formats
radians to the desired DD:MM:SS format with an expressed precision of
three decimal seconds.

**Syntax:**

FORMATMEAS(X(Geometry, TrueMeas, Radian), FormatType.Angle,
DegreesMinutesSeconds, Precision)

**Return Type:**  Text

**Elements:**

Geometry:  The geometry field for which you want to return the X
coordinate in DD:MM:SS.

Precision:  The precision of decimal seconds.

**Examples:**

FORMATMEAS(X(Input.Geometry, TrueMeas, Radian), FormatType.Angle,
DegreesMinutesSeconds, 3)

**Remarks:**

The coordinate returned will be based on the feature class coordinate
system and NOT the GeoWorkspace coordinate system.

The coordinate is returned only for PointGeometry, OrientedPointGeometry
and TextPointGeometry.  For other geometries, this function returns a
NULL value.

### Calculate Easting or Longitude by Using the \"X\" Function {#calculate-easting-or-longitude-by-using-the-x-function .heading3}

**Description:**

The X function returns the X coordinate (easting or longitude) of the
geometry.

**Syntax:**

X(Geometry, MeasType, UnitOfMeasure)

**Return Type**:  Double

**Elements:**

Geometry:  The geometry field for which you want to return the X
coordinate.

MeasType:  The active reference space (TrueMeas or ProjectedMeas) used
for performing measurements.

UnitOfMeasure:  The angular (if MeasType is TrueMeas) or linear (if
MeasType is ProjectedMeas) unit in which the geometry is to be measured.

**Examples:**

To calculate the projected value of X:

X(Input.Geometry, ProjectedMeas, Meter)

To calculate the longitude in Degrees:

X(Input.Geometry, TrueMeas, Degree)

**Remarks:**

The coordinate is returned only for PointGeometry, OrientedPointGeometry
and TextPointGeometry.  For other geometries, this function returns a
NULL value.

If the geometry is not defined (NULL value), the NULL value is returned.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When using the X or Y functions
with the Unit of Measure set to DegreesMinutesSeconds, the output will
be seconds expressed to double precision.  For example:
X(input.geometry,TrueMeas,DegreesMinutesSeconds) outputs seconds.nnnnnn.
 The same holds true for the format of dd.mmssss.

### Calculate \"longitude,latitude\" in Degrees:Minutes:Seconds (DD:MM:SS) {#calculate-longitudelatitude-in-degreesminutesseconds-ddmmss .heading3}

**Description:**

This example calculates longitude and latitude where the longitude and
latitude are separated by a comma (For example:
  86:41:17.214,34:41:58.884).

**Syntax:**

FORMATMEAS(X(Geometry, TrueMeas, Radian), FormatType.Angle,
DegreesMinutesSeconds, Precision)+\',\'+FORMATMEAS(Y(Geometry, TrueMeas,
Radian), FormatType.Angle, DegreesMinutesSeconds, Precision)

**Return Type:**  Text

**Elements:**

Geometry:  The geometry field for which you want to return the X
coordinate in DD:MM:SS.

Precision:  The precision of decimal seconds.

**Examples:**

FORMATMEAS(X(Input.Geometry, TrueMeas, Radian), FormatType.Angle,
DegreesMinutesSeconds, 3)+\',\'+FORMATMEAS(Y(Input.Geometry, TrueMeas,
Radian), FormatType.Angle, DegreesMinutesSeconds, 3)

**Remarks:**

The coordinate returned will be based on the feature class coordinate
system and NOT the GeoWorkspace coordinate system.

The coordinate is returned only for PointGeometry, OrientedPointGeometry
and TextPointGeometry.  For other geometries, this function returns a
NULL value.

### Append Words in Functional Attributes, Analytical Merge, or Update Attributes {#append-words-in-functional-attributes-analytical-merge-or-update-attributes .heading3}

**Description:**

This example appends the word \"COUNTY\" to the County_Name of each
county.

**Dataset:**

USA sample data

**Solution:**

The text can be concatenated using the **Expressions** dialog box. The
text can be derived from other text attribute columns.  The text can
also be user defined as long as it is enclosed in quotes.

The following example **Functional Attributes** expression would result
in a new attribute comprised of county_name county, state (that is,
Adams County, WISCONSIN).

Input.COUNTY_NAME+\" \"+\"COUNTY\"+\",\"+\" \"+Input.STATE_NAME

**Return Type:**  Text

### Get the Population Density {#get-the-population-density .heading3}

**Description:**

This example gets the top five counties ranked by Hispanic population
density.

**Dataset:**

USA sample data

**Solution:**

Density is measured as a value/unit area (that is, the number of
Hispanic people / square mile).

Input.HISPPOP/AREA(Input.Geometry,TrueMeas,SquareMile)

The previous expression will result in fractional numbers.  Because it
is desirable to calculate the number of whole people per mile, a
rounding can be used.

ROUND(Input.HISPPOP/AREA(Input.Geometry,TrueMeas,SquareMile),0)

The resultant query can be displayed in a data window, then sorted
descending after selecting the newly created Hispanic Pop Density
attribute.  The solution using the USA sample data would be:

1\. New York County, New York

2\. Bronx County, New York

3\. Kings County, New York

4\. Queens County, New York

5\. Hudson County, New Jersey

Keep in mind that statistics can be misleading.  For example, the
results could be quite different if you are looking for the top five
counties with the highest percent of Hispanic population. (Comparing
Hispanic population to Total Population).

ROUND(Input.HISPPOP/Input.POP, 2)\*100

1\. Starr County, Texas

2\. Maverick County, Texas

3\. Web County, Texas

4\. Jim Hogg County, Texas

5\. Brooks County, Texas

**Return Type:**  Text

### Miscellaneous Examples {#miscellaneous-examples .heading3}

**Objective:**  To determine which compound feature types contain only
area geometry by assigning a value of \"1\" to the functional attribute
if the FILTERAREAL Function is TRUE.  The functional attribute
expression is as follows:

IF(FILTERAREAL(Input.Geometry1) IS NOT NULL, 1, 0)

You can then use an attribute query to find all compound features where
the FunctionalAttribute=1.

**Objective:**  To find the travel time of a road segment based on the
maximum speed.  The functional attribute expression is as follows:

ROUND(LENGTH(Input.Geometry, TrueMeas, Mile)/Input.maxspeed\*60, 2)

**Objective:**  To merge areas having common boundaries but preserving
the common boundary.

Perform an analytical merge based on spatial touching or some attribute.

Change the Merge(Geometry1) to CREATECOLLECTION(Geometry1).

**Objective:**  To merge gaps in collections in linear geometries.

Perform a functional attribute query and create a functional attribute.
 The functional attribute expression is as follows:

NewGeom = CREATEPOLYLINE(POINTS(Geometry1),OrderBy)

Usage or OrderBy is optional based on the requirement.

\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--
        \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-- (one record geometry)

will become

\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

**Objective:**   To find all collections.  The functional attribute
expression is as follows:

IF(COUNT(GEOMETRIES(Input.Geometry1))\>1, \'Collection\', \'\')

**Objective:**   To get boundary lines of areas.  The functional
attribute expression is as follows:

MERGE(SEGMENTS(Geometry))

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Functions](183109.htm){target="_self"}                               |
|                                                                       |
| [Expression Functions](expression_functions.htm){target="_self"}      |
|                                                                       |
| [Data Types](fadata_types.htm){target="_self"}                        |
|                                                                       |
| [Identifiers](faidentifiers.htm){target="_self"}                      |
|                                                                       |
| [Operands](operands.htm){target="_self"}                              |
|                                                                       |
| [Operators](faoperators.htm){target="_self"}                          |
|                                                                       |
| [Operator Precedence](faoperator_precedence.htm){target="_self"}      |
|                                                                       |
| [Table of Operators](fatable_of_operators.htm){target="_self"}        |
|                                                                       |
| [Functions](fafunctions.htm){target="_self"}                          |
|                                                                       |
| [Constants](faconstants.htm){target="_self"}                          |
|                                                                       |
| [Expressions](dp_expressions.htm){target="_self"}                     |
|                                                                       |
| [Reserved Keywords](fareserved_keywords.htm){target="_self"}          |
|                                                                       |
| [Expression Function                                                  |
| Packages](ExpressionFunctionPackagesNew_1.htm){target="_self"}        |
+-----------------------------------------------------------------------+
