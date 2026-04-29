# GFeature Object

A Feature can be understood as one object from the real world, modeled
by the Advanced Feature Model. The real world object can be physical,
such as a river, a road, or a parcel, or it can be logical, such as a
relationship between two features. Features can be simple or complex.
Simple features are described by a set of numeric or textual attributes.
Complex features can consist of other features. An example of a complex
feature is an airport that may consist of runways, roads, parcels,
buildings, and so forth, which themselves are features. Application
programmers can access and manipulate features through feature
interfaces. Features can be broken down into operations and rules,
attributes (also known as properties), and association roles (also known
as relationships).

### Supported Interfaces

The **GFeature** object supports the following interfaces:

- [**GFeature Interface**](PW_GFeature_Object.htm)

- [**GExtensions Interface**](PW_GExtensions_Object.htm)

The **GExtensions** interface can be used to return a **GRecordset**
object by asking for the \"Recordset\" extension.
