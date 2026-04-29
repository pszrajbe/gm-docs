# Open Method

### Description

The **Open** method opens an existing workspace and returns a
**Document** object for the workspace. At minimum, this method requires
the name and path of the workspace file to open. Optionally, the
**Open** method can open the workspace with or without the database
connections, Data View data, and Map View data that are stored in the
specified template.

An optional Boolean argument handles the inclusion or exclusion of
stored connections and data. If this argument is **True** or is omitted,
the **Open** method establishes the database connections and loads the
Map View and Data View data stored with the workspace file.

### Syntax

object.**Open(*fileName, connect*)**

### Elements

**object**

Required. The **Application** object.

**fileName**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the document to open. If the document is
not in the directory specified by the default path, include the path
along with the filename.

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

### Return Value

***DataType:*** **Document** object\
***Description:*** A **Document** object representing the workspace.
Applicable properties for the **Document** object (such as the
**BackgroundColor** property) are set to the last-saved workspace
characteristics. Whether the **Document** object receives the Data View,
Map View, and connection data stored in the workspace is optional.

### Remarks

Calling the **Open** method with a document file already open
automatically closes the open document file.
