# AddressTransformation Object

### Description

A postal address can be structured in many different ways. A specific
address definition divides an address into several distinct address
elements. Different address structures (definitions) can be chosen for
storage in database and for geocoding (matching) purposes. Here are the
examples:

![](AddressTransformation3.gif){vspace="0" hspace="0" border="0"}

To transform an address from the former format to the latter, the
following four transformation rules should be defined:

![](AddressTransformation4.gif){vspace="0" hspace="0" border="0"}

The **AddressTransformation** object provides a way to transform postal
addresses from one (source) format to another (target) format. It can
also perform the reverse transformation (that is, from the target to
source formats).

The **AddressTransformation** object provides a mechanism to transform
addresses between a pair of address definitions
(**SourceAddressDefinition** and **TargetAddressDefinition**). The
object is not directly creatable. It is an element of the
**AddressTransformations** collection.
