# GetParent Method

### Description

The **GetParent** method takes a root geometry and some descendent
geometry of the root and returns the immediate parent of the descendent.

### Syntax

module.**GetParent(*root, descendent*)**

### Elements

**module**

The **GeometryInfo** module.

**root**

***I/O***: Input ***R/O:*** Required ***DataType:*** Geometry object\
***Description***: The root geometry object which contains the
descendent geometry object.

**descendent**

***I/O***: Input ***R/O:*** Required ***DataType:*** Geometry Object\
***Description***: Some descendent of the root geometry object.

### Return Value

***DataType***: Geometry object

### Remarks

The geometry object returned may be the root geometry if it is the
immediate parent of the descendent. If the descendent is not really a
descendent of the root, an error will be set.
