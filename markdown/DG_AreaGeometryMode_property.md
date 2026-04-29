# AreaGeometryMode Property

### Description

The **AreaGeometryMode** property specifies the type of GML area
geometry to be output (such as Polygon/Surface) when the **GMLVersion**
property is set to output GML 3.0 or GML 3.1.1 or GML 3.2.

### Syntax

object.**AreaGeometryMode**

### Elements

**object**

Required. The **ExportToGMLService** object.

### DataType

Read-Write Integer

### Remarks

This is an optional property. The following constants are used for the
GML area geometry types:

  ---------------- ----------- -------------
  **Constant**     **Value**   **Meaning**
  *gmGMLPolygon*   0           Polygon
  *gmGMLSurface*   1           Surface
  ---------------- ----------- -------------

The default value is *gmGMLPolygon*.
