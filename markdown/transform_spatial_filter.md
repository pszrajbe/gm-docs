###### Spatial Filter Transformation {#t342950 .heading6}

Spatial filter transformations let you filter the data, based on an
area. When you apply a spatial filter to the given input feature class,
only the features within the area that is defined by the filter are
processed.

**Spatial filter**

**Input geometry name**

Displays a drop-down list of the names of the geometry fields of the
input feature class, from which you can select the geometry field name
on which the spatial filter is to be applied.

**Filter feature class**

Displays a drop-down list of the feature classes from the input
connections, from which you can select a feature class to be used as the
filter for the feature class for which this transformation is being
defined.

**Identifying attribute**

Displays a drop-down list of the attributes for the selected filter
feature class, from which you can select the attribute whose value you
want to identify the specific feature occurrence to be used as the
filter. This option is only enabled if the **Filter feature class** has
been defined.

**Value**

Displays a drop-down list of the values of the attribute that was
selected as the **Identifying attribute**. From this list, you select
the value that will identify the specific feature occurrence to be used
as the filter. (If more than one row matches the specified criteria, the
first row returned is used.)  This option is only enabled if the
**Identifying attribute** has been defined.

**Filter geometry column**

Displays a drop-down list of the names of the geometry fields of the
filter feature class, from which you can select the geometry field name
to be used as the filter. This option is only enabled if the
**Identifying attribute** has been defined.

**Spatial operator**

A symbol or expression in a database query that represents the spatial
relationship between two geometries. The spatial operators included for
spatial filter transformations are:

\- Entirely contains

\- Entirely contained by

\- Touches (default)

\- Not Touches

\- Clip
