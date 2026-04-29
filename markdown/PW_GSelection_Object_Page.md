# GSelection Object

The **GSelection** object is returned from the **OpenSelection** method
of the **GFeatureClass** interface. Although the object returned is a
**GRecordset** object, the selection object can be retrieved by
requesting the \"Selection\" extension using the **GetExtension** method
of the **GRecordset** object. The **GSelection** object provides the
programmer with the criteria used to open a selection.

### Supported Interfaces

The **GSelection** object supports the following interfaces:

- [**GSelection Interface**](PW_GSelection_Object.htm)

- **GRecordset Interface**

- [**GExtensions Interface**](PW_GExtensions_Object.htm)

The **GExtensions** interface can be used to return a **GFeatureClass**
object by asking for the \"FeatureClass\" extension.
