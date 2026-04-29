# IGMCustomFilterService Interface

### Description

The **IGMCustomFilterService** interface defines the specification for
user-defined service objects that are used in conjunction with the
**CustomFilterPipe**. The interface defines how the **CustomFilterPipe**
interacts with the service object. **CustomFilterPipe** takes the
service object as input, and that object must support a common interface
for persistence, input validation, and row filtering.

Other properties and methods specific to the filtering operations being
performed (for example, an SQL "where" clause string for attribute-based
filtering) typically exist on another interface to the same object.

### Remarks
