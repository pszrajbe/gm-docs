# GOperation Interface

### Description

An operation object implements this interface, and this object
represents one behavior/operation of a data-bound object. The operation
object is created by calling the **GetOperation** method. If no
data-bound object is passed to the **GetOperation** method, the
data-bound object must be passed through an alternate interface that is
defined by the **Type** property. The operation may support an advisor
object which can be used to send information to the operation and to
receive events from the operation. The operation is started when the
**Invoke** method is executed.

### Remarks
