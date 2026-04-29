# OriginatingRecordsets Property

### Description

The **OriginatingRecordsets** property returns a list of recordsets. The
list of recordsets was determined by traversing the hierarchy of pipes
back to the originating recordsets. Each originating recordset is added
to the list. Note that there are a variety of originating recordsets,
but the main ones on the client side are output from the CustomDataPipe,
ConnectionPipe, and OriginatingPipe.

### Syntax

object.**OriginatingRecordsets**

### Elements

**object**

Required. The **PipeTraversal** object.

### DataType

Read-only GRecordsets

### Remarks

The output is a GRecordsets collection with each originating recordset
contained within the collection. If any recordsets in the hierarchy does
not support this extension, then the pipe traversal will fail, and this
property will return an exception.
