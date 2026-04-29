# AddressDefinition Object

### Description

A postal address can be structured in many different ways. A specific
address definition divides an address into several distinct address
elements. Different address structures (definitions) can be chosen for
storage in a database and for geocoding (matching) purposes. Here are
the examples:

![](AddressDefinition.gif){vspace="0" hspace="0" border="0"}

The **AddressDefinition** object defines an address structure. It
contains several address elements (**AddressElement** objects that are
organized into an **AddressElements** object). The object also allows
you to do the following:

- Get the index of any address element given its name.
- Compare the object with another **AddressDefinition** object.

The object is not directly creatable. It is used in the
**AddressTransformation** and **GeocodingModel** objects to define
address structures.

The **AddressTransformation** object provides a mechanism to transform
addresses between a pair of address definitions
(**SourceAddressDefinition** and **TargetAddressDefinition**).

The **GeocodingModel** exposes a base address definition to be used
during geocoding for address matching against geocoding datasets
referenced via a **GeocodingDirectory** object. It also includes two
collections of transformations between possible source addresses and the
base address.

The first collection contains possible (predefined) reference data
transformations to be used during *AGI* file generation, and the second
collection contains possible (predefined) transformations of addresses
to be geocoded.
