# AfterFeature Event

### Description

The **AfterFeature** is raised to indicate whether or not the process of
inserting a new feature was performed. If the process was performed, it
does not necessarily mean that a new feature was inserted.

### Syntax

object\_**AfterFeature(*Canceled, FeatureInserted, Bookmark,
Geometry*)**

### Elements

**object**

Required. The **CustomInsertFeatureAdvisor** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not the process of inserting a
new feature was canceled.

**FeatureInserted**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** If the *Canceled* argument is False, this argument
indicates whether or not a new feature was inserted. If the *Canceled*
argument is True, this argument is False.

**Bookmark**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description:*** If the *Canceled* argument is False, and the
*FeatureInserted* argument is True, this argument is the bookmark of the
record added to the GRecordset object for the inserted feature. If the
*Canceled* argument is True, or the *FeatureInserted* argument is False,
this argument is empty.

**Geometry**

***I/O***: Input ***R/O***: Required ***DataType***:Object\
***Description:*** If the *Canceled* argument is False, and the
*FeatureInserted* argument is True, this argument is the geometry of the
inserted feature. If the *Canceled* argument is True, or the
*FeatureInserted* argument is False, this argument is null.

### Remarks
