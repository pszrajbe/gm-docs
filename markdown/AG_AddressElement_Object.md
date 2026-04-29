# AddressElement Object

### Description

A postal address can be structured in many different ways. A specific
address definition divides an address into several distinct address
elements. Different address structures (definitions) can be chosen for
storage in the database and for geocoding (matching) purposes. Here are
the examples:

![](AddressElement.gif){vsspace="0" hsspace="0" border="0"}

The **AddressElement** object defines a single address element within
the address format. The object contains its name (a string intended to
be used in address transformation rules to reference the particular
address element) and its description (a string intended to be used to
designate the address component in the GUI). It can also contain
suggested source field name(s) for the address element in a database.

The object is not directly creatable. It is an element of the
**AddressElements** collection. In its turn, the collection is a part of
the **AddressDefinition** object. These three objects together provide
an ability to explore an address structure.

The **AddressTransformation** object provides a mechanism to transform
addresses between a pair of address definitions
(**SourceAddressDefinition** and **TargetAddressDefinition**).

The **GeocodingModel** exposes a base address definition to be used
during geocoding for address matching against geocoding datasets
referenced via a **GeocodingDirectory** object. It also includes two
collections of transformations between possible source addresses and the
base address. The first collection contains possible (predefined)
reference data transformations to be used during AGI file generation,
and the second collection contains possible (predefined) transformations
of addresses to be geocoded.
