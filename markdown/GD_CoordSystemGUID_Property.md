# CoordSystemGUID Property

### Description

The **CoordSystemGUID** property returns the GUID of the coordinate
system. The coordinate system GUID is a value in the CSGUID column of
the GCoordSystemTable.

------------------------------------------------------------------------

**Note:** A return value of VT_NULL indicates that the coordinate system
is indeterminate through GDO.

------------------------------------------------------------------------

The **CoordSystemGUID** property can set the coordinate system GUID if
both the following conditions exist:

1.  The object owning the **GFields** collection to which the **GField**
    appends is a **GTableDef** object.
2.  The **GField** object has not been appended to the **GFields**
    collection.

### Syntax

object.**CoordSystemGUID**

### Elements

**object**

Required. The **GField** object.

### DataType

The read/write characteristics depend on the object owning the
**GField** object as follows:

**GIndex** Read-only Variant

**GRecordset** Read-only Variant

**GTableDef** Read-write Variant before **GField** object is appended to
**GFields** collection; Read-only Variant after **GField** object is
appended to **GFields** collection

### Remarks

The **CoordSystemGUID** property is only applicable for **GField**
objects with a [**Type**](GD_Type_Property00000095.htm) property setting
of *gdbSpatial* or *gdbGraphic*. Setting or returning this property for
any other field type results in an error.

The **CoordSystemGUID** property value must match a value in the CSGUID
column of the GCoordSystemTable. Otherwise, an error results.
