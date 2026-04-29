# OnLoad Method

### Description

The **OnLoad** method is called when the service object associated with
the **CustomFieldsPipe** is returned from its persisted state. At this
point, the service object can load its data to its internal store, or it
can retrieve data directly from the **CustomFieldsPipe's**
ExtendedPropertySet.

### Syntax

ObjectInterface.**OnLoad(*ExtendedPropertySet*)**

### Elements

**object**

Required. The **IGMCustomFieldsService** interface.

**ExtendedPropertySet**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description:***

### Return Value

None

### Remarks

The purpose of this method is to load data from the
**CustomFieldsPipe's** ExtendedPropertySet. It will throw an exception
if the object fails to load its data from the extended property set.
