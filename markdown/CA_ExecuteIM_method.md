# Execute Method

### Description

The **Execute** method imports metadata content from the file that is
specified by the **InputFileName** property.

### Syntax

object.**Execute()**

### Elements

**object**

Required. The **ImportCatalogRecordService** object.

### Remarks

The properties **CatalogConnection**, **InputFileName** and **Format**
must be set before calling this method. In case of an error while
importing, an exception is raised. By default, the location of the log
file is set to the folder where the input file exists and the name is
set to *\_.log*. If this location is write-protected, the default
location is the system temp location.
