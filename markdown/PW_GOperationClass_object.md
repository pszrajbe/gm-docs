# GOperationClass Interface

### Description

The **GOperationClass** interface defines one behavior or operation that
can happen to a data-bound object. An operation is assigned to a
data-bound object. The **GOperationClass** interface provides a common
interface on all operation classes. An instance of an operation class
can be created through the **GetOperation** method, which takes as input
0 or 1 instance of the owning data-bound object. Operation classes may
be derived from other operation classes. The operation class provides a
descriptive attribute of itself through the **Type** property.

### Remarks
