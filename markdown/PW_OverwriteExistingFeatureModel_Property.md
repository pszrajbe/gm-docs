# OverwriteExistingFeatureModel Property

### Description

The **OverwriteExistingFeatureModel** specifies whether or not the
FeatureModel should be overwritten if it already exists.

### Syntax

object.**OverwriteExistingFeatureModel**

### Elements

**object**

Required. The **AFMImportService** object.

### DataType

Read-Write Boolean

### Remarks

This property is optional. The default value is True. If the value is
False, the FeatureClasses specified in the XML file and not already
present in the FeatureModel are appended to the existing FeatureModel,
while FeatureClasses that already exist in the FeatureModel are not
imported. If the value is True, the entire FeatureModel is replaced.
