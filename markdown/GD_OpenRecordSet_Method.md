# OpenRecordset Method

### Description

The **OpenRecordSet** method opens and returns a **GRecordset** object
containing records that meet query criteria of an SQL string and
(optionally) spatial constraints. At minimum, the **OpenRecordSet**
method requires an SQL string as input. This string can be as simple as
the name of a **GTableDef** object (which results in a selection of all
records in the table) or can include SQL operators (such as a WHERE
clause).

Furthermore, the record set type and data manipulation characteristics
of the record set can be specified in the **OpenRecordset** method. The
record set type can be dynaset or snapshot. Data manipulation
characteristics include opening the record set as read-only,
append-only, and so forth.

A spatial filter restricts the records placed in the record set to only
those that meet a spatial relationship to a specified geometry object.
For example, a spatial filter could restrict the record set to only
those records containing features that intersect a given linear geometry
feature.

A spatial filter requires that the **GTableDef** object specified in the
SQL statement have a **GField** object that contains feature geometry
data. This field must be of type *gdbSpatial* or *gdbGraphic*. The
spatial filter is specified through three arguments as follows:

- The geometry object by which to restrict the records selected for the
  record set
- The spatial relationship (contains, intersects, and so forth) to the
  specified geometry object
- The name of the **GField** object of the table referenced in the SQL
  input statement that contains the feature geometry data

If spatial constraints are used, the **OpenRecordSet** method applies
the spatial filter (geometry object and spatial relationship) with the
geometry stored by the specified geometry **GField** object.

### Syntax

object.**OpenRecordSet(*Name,*** ***Type,*** ***options,
SpatialOperator, SpatialGeometryFilter, GeometryFieldName*)**

### Elements

**object**

Required. The **GDatabase** object.

**Name**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** A string containing an SQL query statement
specifying, at minimum, the table from which to extract records. For
snapshot-type and Dynaset-type record sets the *SQLString* argument can
be a **GTableDef** name or an SQL statement.

**Type**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The type of recordset to open. This type can be a
dynaset or a snapshot. The *gdbOpenDynaset* type is the default setting.

[![](list.gif){border="0" width="12"
height="11"}](GD_untitled00000103.htm) Select to display values for this
argument.

**options**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Controls the actions that can be performed on the
data in the recordset. For example, the recordset can be opened in a
read-only mode. A combination of options is allowed by adding their
values.

[![](list.gif){border="0" width="12"
height="11"}](GD_untitled00000101.htm) Select to display values for this
argument.

**SpatialOp**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Integer\
***Description:*** This argument specifies the operator to use in the
criteria for opening the recordset. For example, the recordset can be
restricted to only those items that intersect one another.

[![](list.gif){border="0" width="12"
height="11"}](GD_untitled00000106.htm) Select to display values for this
argument.

------------------------------------------------------------------------

**Note:** Values for this argument depend on the geometry type of the
features referenced by the SQL string and of the geometry object used in
the spatial filter. For example, a line feature cannot contain an area
feature.

------------------------------------------------------------------------

**spatialGeometryFilter**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** This argument specifies a geometry blob used in
conjunction with the spatial operator. This blob can be point, linear,
or areal. The spatial operator takes on predictable set behavior based
on the data type (for example, linear (1d) spatial operands can
"contain" linear or point (0d) geometry, but not areal (2d) geometry).

**GeometryFieldName**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The name of the **GField** object for the
**GTableDef** object referenced in the *SQLString* argument, that
contains geometry data. The type for this field must be *gdbSpatial* or
*gdbGraphic*.

### Return Value

***DataType:*** GRecordset object\
***Description:*** A **GRecordset** object containing records meeting
specified SQL and spatial requirements.

### Remarks
