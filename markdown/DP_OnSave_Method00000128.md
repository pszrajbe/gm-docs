# OnSave Method

### Description

The **OnSave** method is called when a service object is associated with
the **CustomFilterPipe**, and the **OutputRecordset** property of the
**CustomFilterPipe** is first referenced. It is also called on a close
and reopen of the recordset. It passes the ExtendedPropertySet to the
service object through this method so that the service object can save
its data.

### Syntax

ObjectInterface.**OnSave(*ExtendedPropertySet*)**

### Elements

**object**

Required. The **IGMCustomFilterService** interface.

**ExtendedPropertySet**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description:***

### Return Value

***DataType***: Boolean\
***Description:*** The method returns *True* if the object needed to
save data, and *False* if it did not. This flag is used by the
**CustomFilterPipe** to determine if it needs to repopulate the
recordset. *True* means that re-population should occur.

### Remarks

The purpose of the **OnSave** method is so that the service can save its
data to the ExtendedPropertySet of the **CustomFilterPipe**. It will
throw an exception if the object fails to store its data in the extended
property set.
