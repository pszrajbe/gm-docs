# Association Interfaces

This section describes the set of interfaces that enable the definition
of associations between features (feature classes and features). Just as
the basic feature model defines a group of interfaces at the feature
class level (interfaces with the suffix "Class" such as AttributeClass)
and another group of interfaces at the feature level (such as
Attribute), the association interfaces distinguish between association
role classes and association roles themselves. Associations are from the
perspective of feature classes and features seen via association roles.
So at the feature class level we can find Association Role Classes,
while at the feature level Association Role objects are used. In
addition, an Association Role Class (the **GAssociationRoleClass**
object) supports a set of events.
