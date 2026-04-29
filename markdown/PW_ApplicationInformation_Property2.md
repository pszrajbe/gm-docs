# ApplicationInformation Property

### Description

The **ApplicationInformation** property specifies the
**ApplicationInformation** object that is used by this operation.

### Syntax

object.**ApplicationInformation**

### Elements

**object**

Required. The **CustomSnapAdvisor** object.

### DataType

Read-only **ApplicationInformation**.

### Remarks

The **PreferenceSet** property and the **AddView** and **RemoveView**
events are used on this object. The view allows the Snap Operation to
obtain the storage to projection scale when needed. This property is
initialized with an empty **ApplicationInformation** object, and it must
be populated by the user before the operation object is invoked.
