# GMRecordsets Object

### Description

The **GMRecordsets** collection is a collection of
[**GRecordset**](ms-its:GRHGDO.chm::/GD_GRecordset_object.htm){target="_top"}
objects. The definition of **GMRecordsets** is inherited from the
[**GRecordsets**](ms-its:GRHGDO.chm::/GD_GRecordsets_object.htm){target="_top"}
collection that is read-only. In this case, you can typecast from the
**GMRecordsets** to the **GRecordsets** collection and access the items
using a read-only version of the collection.

The following example will succeed:

Dim objGRecordsets as GRecordsets\
Dim objGMRecordsets as GMRecordsets\
Set objGRecordsets = objGMRecordsets
