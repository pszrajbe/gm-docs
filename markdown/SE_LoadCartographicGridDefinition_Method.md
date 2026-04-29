# LoadCartographicGridDefinition Method

### Description

The **LoadCartographicGridDefinition** method lets you input the name of
an XML file that is a valid instance of a CartographicGrid schema
definition. This method loads the parameter values for a subsequent call
to the **PlaceCartographicGrid** method.

### Syntax

object.**LoadCartographicGridDefinition(*LayoutView, XMLName*)**

### Elements

**object**

Required. The **LayoutWindowPlacementService** object.

**LayoutView**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The LayoutView object.

**XMLName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of XML file name that is an instance of the
Cartographic Grid schema.

### Return Value

***DataType***: Boolean\
***Description***: True if the XML file was loaded successfully; False
otherwise.

### Remarks

THis method must be called before calling the **PlaceCartographicGrid**
method.
