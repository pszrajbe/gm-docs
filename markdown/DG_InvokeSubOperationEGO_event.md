# InvokeSubOperation Event

### Description

The **InvokeSubOperation** event is raised to indicate that the
operation object of the specified type with the specified advisor is
about to be invoked.

### Syntax

object\_**InvokeSubOperation(*OperationType, Advisor*)**

### Elements

**object**

Required. The **CustomEditGeometryAdvisor** object.

**OperationType**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The type of operation that is being invoked.

**Advisor**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The operation advisor that is being used.
