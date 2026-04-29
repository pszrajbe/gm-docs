# OpenSelection Method

### Description

The **OpenSelection** method opens a new data selection defined by an
optional spatial and/or attribute filter that is applied to the
referenced data source. The data selection represents a group of
features that satisfy the criteria of given filters. This group of
features is expressed in the form of a **GRecordset** object. (Note that
the parameters for this method are the same as those of the
**GDatabase.OpenRecordset** method.)

### Syntax

object.**OpenSelection(*strFilter, vType, vOptions, vSpatialOperator,
vSpatialFilter, vGeometryFieldName)*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**strFilter**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The *where* clause of an SQL statement without the
where key word. Example: \"Type = 'Closed'\" This argument can be also
empty string to select the whole table.

**vType**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: The type of recordset to open. This type can be a
dynaset or a snapshot. The *gdbOpenDynaset* type is the default setting.

[![](list.gif){border="0" width="12"
height="11"}](GD_untitled00000103.htm) Select to display values for this
argument.

**vOptions**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: Controls the actions that can be performed on the
data in the recordset. For example, the recordset can be opened in a
read-only mode. A combination of options is allowed by adding their
values.

[![](list.gif){border="0" width="12"
height="11"}](GD_untitled00000101.htm) Select to display values for this
argument.

**vSpatialOperator**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: This argument specifies the operator to use in the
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

**vSpatialFilter**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: This argument specifies a geometry blob used in
conjunction with the spatial operator. This blob can be point, linear,
or areal. The spatial operator takes on predictable set behavior based
on the data type (for example, linear (1d) spatial operands can
"contain" linear or point (0d) geometry, but not areal (2d) geometry).

**vGeometryFieldName**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: The name of the **GField** object for the
**GTableDef** object referenced in the *SQLString* argument that
contains geometry data. The type for this field must be *gdbSpatial* or
*gdbGraphic*.

### Return Value

***DataType***: **GRecordset**\
***Description***:

### Remarks
