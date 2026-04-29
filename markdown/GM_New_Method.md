# New Method

### Description

The **New** method creates a new workspace and returns a new
**Document** object for that workspace. This method can be used with or
without arguments. Using this method without arguments opens a new
workspace containing a Map Window with an empty legend (because it does
not open a template file).

Optionally, the **New** method can create a new **Document** object
based on a specified template. Furthermore, this method can create the
new document with or without the database connections, Data View data,
and Map View data that are stored in the specified template.

The **New** method has three optional arguments. Two arguments are for
specifying a template, and the other is for including or excluding
stored connections and data. Specifying a template requires the template
name and path (if necessary) and the class identification number
(*clsid*).

### Syntax

object.**New(*templateName, clsid, connect*)**

### Elements

**object**

Required. The **Application** object.

**templateName**

***I/O***: Input ***R/O:*** Optional ***DataType:*** String\
***Description:*** The template file on which to base the new document.
Include the path if this file is not in the directory specified in the
default path. This argument requires that the *clsid* argument also be
specified.

**clsid**

***I/O***: Input ***R/O:*** Optional ***DataType:*** String\
***Description:*** The class identification number for the specified
template file. This argument requires that the *templateName* argument
also be specified.

The class identification number is used by the registry. Therefore, it
must be in proper registry format as follows:

{76836DC0-AB3B-11CF-83DF-0800364AFF01}

**connect**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Boolean\
***Description:*** Determines whether the **Document** object uses the
database connection(s) that is stored in the template. If this value is
**True**, the **Document** object is created with the stored connections
and data. If this value is **False**, the **Document** object is created
without the stored connections and data.

The default value for the *connect* argument is **True**. Therefore,
omitting this argument creates the **Document** object with connections
and loads Data View and Map View data stored in the template.

This argument can be supplied in addition to or exclusive of the other
arguments.

### Return Value

***DataType:*** **Document** object\
***Description:*** A new **Document** object representing the workspace.
Applicable properties for the **Document** object (such as the
**BackgroundColor** property) are set to the corresponding workspace
template characteristics. Whether the **Document** object receives the
Data View, Map View, and connection data stored in the workspace
template is optional.

### Remarks

If there is a document file currently open, close it before calling the
**New** method.
