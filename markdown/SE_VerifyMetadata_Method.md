# VerifyMetadata Method

### Description

The **VerifyMetadata** method updates application metadata to ensure
that all features that appear in the database server\'s metadata also
appear in application metadata.

### Syntax

object.**VerifyMetadata**

### Elements

**object**

Required. The **MetaDataService** object.

### Remarks

Typically, the **VerifyMetadata** method is used when a server
connection is established. If no server metadata table exists, all the
server tables are treated as features. Since this is a costly operation,
it is best to perform it once as the database is created and then on a
periodic basis if feature class definition operations are common. If the
metadata is fairly static, this method does not need to be run.
