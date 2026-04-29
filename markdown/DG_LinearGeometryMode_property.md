# LinearGeometryMode Property

### Description

The **LinearGeometryMode** property specifies the type of GML linear
geometry to be output (such as LineString/Curve) when the **GMLVersion**
property is set to output GML 3.0 or GML 3.1.1 or GML 3.2.

### Syntax

object.**LinearGeometryMode**

### Elements

**object**

Required. The **ExportToGMLService** object.

### DataType

Read-Write Integer

### Remarks

This is an optional property. The following constants are used for the
GML linear geometry types:

  ------------------- ----------- ----------------------------------------------------------------------
  **Constant**        **Value**   **Meaning**
  *gmGMLLineString*   0           LineString
  *gmGMLCurve*        1           Curve
  *gmGMLHybrid*       2           LineString (all linear geometries) and/or Curve (all arc geometries)
  ------------------- ----------- ----------------------------------------------------------------------

The default value is *gmGMLHybrid*.
