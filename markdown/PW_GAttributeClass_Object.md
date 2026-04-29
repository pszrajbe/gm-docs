# GAttributeClass Interface

### Description

The **GAttributeClass** interface defines one Attribute of a feature
class. The **GAttributeClass** is assigned to the feature class, and its
name identifies the **GAttributeClass** within one feature class. The
**GAttributeClass** is defined by its name and by its data source. The
**GAttributeClass** only provides a description of the attribute. When a
request is made for a feature attribute, the attribute is automatically
created using the **GetAttribute** method on this interface. In
addition, a **GAttributeClass** supports a set of events.

### Remarks
