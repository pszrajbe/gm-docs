# GetComponentCount Method

### Description

The **GetComponentCount** method returns the number of components
contained by the given geometry object.

### Syntax

module.**GetComponentCount(*geometry*)**

### Elements

**module**

The **GeometryInfo** module.

**geometry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Geometry object\
***Description***: The geometry for which to get the number of
components.

### Return Value

***DataType***: Long

### Remarks

An error is returned if the geometry object does not support components.
