# Database Property

### Description

The **Database** property returns the database where all data and
metadata is stored (may not include AFM metadata). The AFM metadata may
also reside in this database, but that is managed by the persistence
system. The persistence system could have a secondary connection to
another form of storage for AFM metadata.

### Syntax

object.**Database**

### Elements

**object**

Required. The **GFeatureModel** interface.

### DataType

Read-only **GDatabase**

### Remarks
