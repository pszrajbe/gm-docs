# GAttribute Interface

### Description

The **GAttribute** interface is implemented by the **GAttribute**
object, which represents one attribute of a feature. The **GAttribute**
object is created by the **GAttributeClass** object for a given feature
via the **GetAttribute** method. Feature objects use Attribute objects
as members of their interface. However, the Attribute object may also
need to access the feature, for example to access other interface
members (attributes or operations). How the value is generated or stored
depends on the actual Attribute implementation. For example, an
Attribute called *GDO persistent attribute* may synchronize its value
with the value of a **GField** object, while another attribute called
*length attribute* may calculate its value at runtime from the length of
a feature\'s linear primary geometry.

### Remarks
