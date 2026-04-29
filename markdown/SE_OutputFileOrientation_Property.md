# OutputFileOrientation Property

### Description

The **OutputFileOrientation** property specifies the orientation of the
output raster file to be exported. The property is used only when the
**OutputFileType** is set to *gmRenderToRasterFileTIFFGroup4*.

### Syntax

object.**OutputFileOrientation**

### Elements

**object**

Required. The **RenderToRasterFileService** object.

### DataType

Read-Write Long

### Remarks

This property is an enumerated type that represents one of two supported
file orientations, as follows:

- *gmRenderToRasterFileRowMajor* -- Row major orientation
- *gmRenderToRasterFileColumnMajor* -- Column major orientation

The default value of this property is *gmRenderToRasterFileRowMajor*.
