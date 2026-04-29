# GetBooleanFormats Method

### Description

The **GetBooleanFormats** method returns a list of all Boolean formats
that have been defined in the database.

### Syntax

object.**GetBooleanFormats(*vBooleanFormats*)**

### Elements

**object**

Required. The **MetadataService** object.

**vBooleanFormats**

***I/O***: Output ***R/O***: Required ***DataType***: Variant\
***Description***: The Boolean formats are returned in the
**vBooleanFormats** parameter as an array of strings. If no Boolean
formats are found in the metadata tables, then the returned list is a
zero length array. A zero length array is also returned if the
underlying metadata tables do not exist.

### Remarks

The users of GeoMedia can define Boolean formats from the list of three
predefined formats (\"Yes/No,\" \"True/False,\" \"On/Off\") or can
define their own custom formats. The metadata tables will contain only
those formats that have been referenced by Boolean fields in the
database.
