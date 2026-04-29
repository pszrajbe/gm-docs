# AFM Proxy Server

The AFM server is an explicit proxy server. The proxy server will not be
seen in the standard list of data servers, as it will not be placed in
the GDO section of the registry. The connection wizard will prompt for
information about the proxy server, and the only information required is
whether or not the user wants to use it. When selected, the proxy server
will be created by the connection wizard. The proxy server is
responsible for connecting to the underlying metadata warehouse.

## [Connection Information]{#Connection}

If the underlying warehouse does not contain the metadata tables that
define an AFM warehouse, the proxy server will delegate all GDO
operations to the underlying server. Given that the connection was
opened for read/write behavior, the server will support both schema
updates and data updates.

If the warehouse does contain the AFM metadata, that information will be
used to modify the operation of the proxy server, as outlined below, to
expose the AFM data model. Given that the connection was opened for
read/write behavior, the proxy server will support both schema updates
and data updates to the underlying data connection.

The ProgID of the underlying server is extracted from the connection
string of the OpenDatabase call. The remainder of the connection string
and the other parameters of the OpenDatabase call are delegated to the
underlying server. The format of the addition to the connection string
is "PROGID=dataserver;" and is placed at the front of the connection
string. For example, PROGID=OracleORW.GDatabase; \...

## [Supported Extensions]{#Extensions}

The Advanced Feature Model is exposed from the GDO proxy server through
extensions on objects within the server. The extensions exist on the GDO
objects, and only exist if the underlying server has the AFM metadata.
For FM0 warehouses, the proxy server delegates a request for an
extension to the proxied server. The list of extensions supported by the
AFM metadata proxy server is as follows:

**GFeatureModel** is exposed as an extension on the **GDatabase**
object. The extension name is \"FeatureModel\". For example, in VB:

Dim myFeatureModel as GFeatureModel\
Set myFeatureModel = MyDB.GetExtension(\"FeatureModel\")

**GFeatureClass** is exposed as an extension on the **GTableDef**
object. The extension name is \"FeatureClass\". For example, in VB:

Dim myFeatureClass as GFeatureClass\
Set myFeatureClass = MyDB.GTableDefs(1).GetExtension(\"FeatureClass\")

**GAttributeClass** is exposed as an extension on the **GField** object,
which is located off the **GTableDef** object. The extension name is
\"AttributeClass\". For example, in VB:

Dim myAttributeClass as GAttributeClass\
Set myAttributeClass =
MyDB.GTableDefs(1).GFields(1).GetExtension(\"AttributeClass\")

**GFeatureClass** is exposed as an extension on the **GRecordset**
object. The extension name is \"FeatureClass\". For example, in VB:

Dim myFeatureClass as GFeatureClass\
Dim myRecordset as GRecordset\
Set myRecordset = MyDB.OpenRecordset(\....)\
Set myFeatureClass = myRecordset.GetExtension(\"FeatureClass\")

**GAttributeClass** is exposed as an extension on the **GField** object,
which is located off the **GRecordset** object. The extension name will
be \"AttributeClass\". For example, in VB:

Dim myAttributeClass as GAttributeClass\
Dim myRecordset as GRecordset\
Set myRecordset = MyDB.OpenRecordset(\....)\
Set myAttributeClass =
myRecordset.Gfields(1).GetExtension(\"AttributeClass\")

The remaining objects would be accessible via cascading references from
these objects.
