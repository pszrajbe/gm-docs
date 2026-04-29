[]{#b320c6b9}

# Delete (AltCoordSystemPaths and Links) Method

### Description

For the **AltCoordSystemPaths** object, the **Delete** method deletes a
named **AltCoordSystemPath** object from the **AltCoordSystemPaths**
collection.

For the **Links** object, the **Delete** method deletes a named **Link**
object from the **Links** collection.

### Syntax

object.**Delete(*Name*)**

### Elements

**object**

Required. The **AltCoordSystemPaths** or **Links** collection object

**Name**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the object to delete. This name must be
255 characters or less and can include embedded spaces.

### Remarks

When searching for the **AltCoordSystemPath** with the given name, the
**AltCoordSystemPaths.Delete** method performs a name comparison which
is case-insensitive. Thus, for example, if an **AltCoordSystemPath**
named "TestPath" exists, then an attempt to delete the
**AltCoordSystemPath** named "Testpath" will result in the deletion of
the **AltCoordSystemPath** named "TestPath." Case-insensitive uniqueness
must be used because other objects such as **ServerTransService** and
**CSSTransformPipe** use GUID strings as **AltCoordSystemPath** names,
and case is indeterminate for such GUID strings.

Note that **Link** names do not have this restriction. Thus, for
example, two links named "TestLink" and "Testlink" can exist as separate
links within the **Links** collection.
