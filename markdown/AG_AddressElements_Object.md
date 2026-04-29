# AddressElements Object

### Description

A postal address can be structured in many different ways. A specific
address definition divides an address into several distinct address
elements. Different address structures (definitions) can be chosen for
storage in a database and for geocoding (matching) purposes. Here are
the examples:

![](AddressElements.gif){vspace="0" hspace="0" border="0"}

The **AddressElements** object is a collection of the address elements
(**AddressElement** objects). It allows you to access any of them by its
index or name.

The **AddressElements** object is an ordered, read-only collection of
**AddressElement** objects. The object is not directly creatable, but it
is embedded in the **AddressDefinition** object. These three objects
together provide the ability to explore an address structure.
