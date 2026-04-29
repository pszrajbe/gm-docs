[]{#45553ca9}

# Add (AltCoordSystemPaths) Method

### Description

The **AltCoordSystemPaths.Add** method creates and adds a new
**AltCoordSystemPath** object to the **AltCoordSystemPaths** collection
object.

### Syntax

object.**Add(*Name*)**

### Elements

**object**

Required. The **AltCoordSystemPaths** object.

**Name**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the **AltCoordSystemPath** object to
create. This name must be 255 characters or less and can include
embedded spaces.

### Remarks

When ensuring the uniqueness of the given name, the
**AltCoordSystemPaths.Add** method performs a name comparison which is
case-insensitive. Thus, for example, if an **AltCoordSystemPath** named
"TestPath" exists, then an attempt to add a new **AltCoordSystemPath**
named "Testpath" will fail. Case-insensitive uniqueness must be used
because other objects such as **ServerTransService** and
**CSSTransformPipe** use GUID strings as **AltCoordSystemPath** names,
and case is indeterminate for such GUID strings.
