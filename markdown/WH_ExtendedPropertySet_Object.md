# ExtendedPropertySet Object

### Description

The **ExtendedPropertySet** object stores and retrieves miscellaneous
user-defined data. For example, the **ExtendedPropertySet** object can
store values for the **Document** object. The objects that support the
**ExtendedPropertySet** object are the **GRecordset**, **GField**,
**GTableDef**, **GDatabase**, **Document** (in the context of the
GeoMedia application framework), and **Query** objects.

**- Remarks for Document and Query objects:**

Methods for this object allow setting and getting of user-defined
property values. The object also fires a **Change** event for sending
notification of changes to any of its constituent property values.

Objects that support the **ExtendedPropertySet** object should access it
as **\<Object\>.PropertySet**. For example, **Document.PropertySet**.
For more information, refer to the supporting object.

**- Remarks for GRecordset, GField, GTableDef, and GDatabase objects:**

When the **ExtendedPropertySet** object is created by a **GRecordset**,
**GField**, **GTabledef**, or **GDatabase** object, it is read-only.
Also, a **Change** event is not fired.

Create the **ExtendedPropertySet** object through the **GetExtension**
method of the **GRecordset** object as follows:

Dim Ext As ExtendedPropertySet, RS As GRecordset

Set Ext = RS.GetExtension(\"ExtendedPropertySet\")

Because the **GRecordset**.**GetExtension** method creates the
**ExtendedPropertySet** object, use an **OriginatingPipe** object or
another pipe to generate the recordset. Recordsets created through the
**OpenRecordset** method do not support extensions.

For more information, see the Extensions & Extended Properties topic.
