# OutputFileType Property

### Description

The **OutputFileType** property specifies the type of the output raster
file to be exported.

### Syntax

object.**OutputFileType**

### Elements

**object**

Required. The **RenderToRasterFileService** object.

### DataType

Read/Write Long

### Remarks

This property is an enumerated type that represents one of the several
supported file types that can be output, as follows:

- *gmRenderToRasterFileBMP* - Bitmap format
- *gmRenderToRasterFileJPEG* - JPEG (JFIF) format
- *gmRenderToRasterFileTIFF* - TIFF format
- *gmRenderToRasterFilePNG* - PNG format
- *gmRenderToRasterFileTIFFGroup4* - TIFF Group 4 format
- *gmRenderToRasterFileTIFFLZ77* - TIFF compressed format
- *gmRenderToRasterFileJP2* - JP2 format

All outputs are 24-bit except TIFF Group 4, which is binary.
