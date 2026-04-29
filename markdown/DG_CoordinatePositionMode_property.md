# CoordinatePositionMode Property

### Description

The **CoordinatePositionMode** property specifies the coordinate
encoding in output GML for linear and areal geometries when the
**GMLVersion** property is set to output GML 3.0 or GML 3.1.1 or GML
3.2.

### Syntax

object.**CoordinatePositionMode**

### Elements

**object**

Required. The **ExportToGMLService** object.

### DataType

Read-Write Integer

### Remarks

This is an optional property. The following constants are used for the
GML geometry types:

  -------------------- ----------- -------------
  **Constant**         **Value**   **Meaning**
  *gmGMLCoordinates*   0           coordinates
  *gmGMLPos*           1           pos
  *gmGMLPosList*       2           posList
  -------------------- ----------- -------------

The default value is *gmGMLCoordinates* for GML 3.0, and *gmGMLPosList*
for GML 3.1.1 or GML 3.2.
