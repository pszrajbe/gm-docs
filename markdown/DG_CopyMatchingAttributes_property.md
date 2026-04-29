# CopyMatchingAttributes Property

### Description

The **CopyMatchingAttributes** property specifies whether the values of
matching attributes are to be copied from the input recordset to the
output recordset.

### Syntax

object.**CopyMatchingAttributes**

### Elements

**object**

Required. The **CustomChangeFeatureClassAdvisor** object.

### DataType

Read-Only Boolean

### Remarks

**CopyMatchingAttributes** takes effect if the attributes\' names match,
if no loss of data occurs while copying values from the input feature\'s
attributes to the output feature, and if the attributes in the output
feature do not have a primary/unique/auto number defined.
