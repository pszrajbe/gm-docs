# ClearFeatureCache Method

### Description

The **ClearFeatureCache** method deletes one or all of the feature cache
files that are created for the **Connection** object.

### Syntax

object.**ClearFeatureCache(*FeatureClassName*)**

### Elements

**object**

Required. The **Connection** object.

**FeatureClassName**

***I/O***: Input***R/O:*** Optional ***DataType:*** String\
***Description:*** The feature class name for which the cache files are
to be deleted.

### Remarks

The input is the name of the feature class for which the feature cache
file is to be deleted. The input is optional and has a default value of
empty string. The root location of the feature cache is the value
specified in the \"FeatureCacheLocation\" property. If the
FeatureClassName is empty, then all the IFC files associated with the
**Connection** will be deleted, for all feature classes and all
coordinate systems. If the FeatureClassName is provided, then only IFC
files associated with the specific feature class will be deleted, but
they will be deleted for all coordinate systems.
