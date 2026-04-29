# JPEGQualityFactor Property

### Description

The **JPEGQualityFactor** property specifies the metrics used for JPEG
compression. The allowed range for this property is 0 to 200. The
default value of **JPEGQualityFactor** is 15.

### Syntax

object.**JPEGQualityFactor**

### Elements

**object**

Required. The **RenderToRasterFileService** object.

### DataType

Read/Write Long

### Remarks

- This property is used when **OutputFileType** equals
  *gmRenderToRasterFileJPEG*, that is, JPEG format.
- Settings of 0 and 1 are internally converted to 2 by RAD.
