# InvokeSubOperation Event

### Description

The **InvokeSubOperation** event is raised to indicate that the
operation object of the specified type with the specified advisor is
about to be invoked. For example, the Properties Operation is invoked to
bring up the Properties dialog box for the features being created in the
output recordset.

### Syntax

object\_**InvokeSubOperation(*OperationType, Advisor*)**

### Elements

**object**

Required. The **CustomChangeFeatureClassAdvisor** object.

**OperationType**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The type of operation being invoked.

**Advisor**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The operation advisor being used.
