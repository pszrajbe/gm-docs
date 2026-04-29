# OutputGeometryDimension Property

### Description

The **OutputGeometryDimension** property specifies the coordinates to be
exported, whether 2D or 3D.

### Syntax

**object.OutputGeometryDimension** = 2

### Elements

**object**

Required. The **ExportToGeoRSSService** object.

### DataType

Read-Write Integer

### Remarks

Optional. The default value is 2. Acceptable values are 2 or 3. The
following examples illustrate the output generated for a point type in
2D format and in 3D format.

\<gml:pos srsDimension=\"2\"\>\
43.2617821022083 73.5918886209743\</gml:pos\>

\<gml:pos srsDimension=\"3\"\>\
43.2617821022083 73.5918886209743 0\</gml:pos\>
