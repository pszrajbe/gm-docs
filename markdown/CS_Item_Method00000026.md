[]{#ee0137eb}

# Item Method

(object by name)

# 

### Description

The **Item** method returns an object from its collection by specifying
the object\'s name.

### Syntax

object.**Item(*Name*)**

### Elements

**object**

Required. The **AltCoordSystemsPaths** or **Links** collection object.

**Name**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the object to return.

### Return Value

***DataType:*** For the AltCoordSystemsPaths collection, an
AltCoordSystemsPath object. For the Links collection, a Link object.\
***Description***: The **AltCoordSystemsPath** or **Link** object
specified by the name.

### Remarks

When searching for the **AltCoordSystemPath** with the given name, the
**AltCoordSystemPaths.Item** method performs a name comparison which is
case-insensitive. Thus, for example, if an **AltCoordSystemPath** named
"TestPath" exists, then an attempt to get the **AltCoordSystemPath**
named "Testpath" will result in the retrieval of the
**AltCoordSystemPath** named "TestPath." Case-insensitive uniqueness
must be used because other objects such as **ServerTransService** and
**CSSTransformPipe** use GUID strings as **AltCoordSystemPath** names,
and case is indeterminate for such GUID strings.

Note that **Link** names do not have this restriction. Thus, for
example, two links named "TestLink" and "Testlink" can exist as separate
links within the **Links** collection.
