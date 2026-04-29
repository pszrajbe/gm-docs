# OutputFileResolution Property

### Description

The **OutputFileResolution** property specifies the resolution at which
the sheet(s) is to be exported.

### Syntax

object.**OutputFileResolution**

### Elements

**object**

Required. The **RenderToRasterFileService** object.

### DataType

Read/Write Long

### Remarks

This property is a positive integer value that represents the resolution
of the image in dots per inch. This will typically be 72, 100, 200, 300
or 600, but can be any positive integer. This property is required
before the **Execute** method can be called, but defaults to a value of
300.
