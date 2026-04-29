# GMLVersion Property

### Description

The **GMLVersion** property specifies the GML version to be output.

### Syntax

object.**GMLVersion**

### Elements

**object**

Required. The **ExportToGMLService** object.

### DataType

Read-Write Integer

### Remarks

This is an optional property. The constants are:

  -------------- ----------- -------------
  **Constant**   **Value**   **Meaning**
  *gmGML212*     0           GML 2.1.2
  *gmGML30*      1           GML 3.0
  *gmGML311*     2           GML 3.1.1
  *gmGML32*      3           GML 3.2
  -------------- ----------- -------------

The default value is *gmGML212*.
