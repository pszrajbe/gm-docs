###### Spatial Query Transformation {#t342952 .heading6}

Spatial query transformations let you define a query that requests
information from the source warehouse about two feature classes that is
based on their spatial relationship to each other.

**Spatial query**

**Input geometry field**

Displays a drop-down list of the names of the geometry fields of the
input feature class, from which you can select the geometry field name
on which the spatial query is to be applied.

**Right feature class**

Displays a drop-down list of the feature classes from the source
connections, from which you can select a feature class to be used as the
other feature class for which this transformation is being defined,
based on its spatial relationship to the first feature class.

**Right geometry field name**

Displays a drop-down list of the names of the geometry fields of the
right feature class, from which you can select the geometry field name
on which the spatial query is defined. This combo box is only enabled if
the **Right feature class** is defined.

**Output status field**

The status of the transformation for each record.

**Spatial operator**

A symbol or expression in a database query that represents the spatial
relationship between two geometries. The **Not** qualifier, if checked,
simply returns the elements from the input feature class or query that
were not found by the selected operator. The spatial operators include
all of the GeoMedia spatial operator options for performing a spatial
query, which are:

\- Meet

\- Touches

\- Contains

\- Contained by

\- Entirely contains

\- Entirely contained by

\- Spatially equal

\- Overlap

\- Within Distance

**Distance**

Lets you specify a distance if the selected spatial operator is *Within
Distance*.
