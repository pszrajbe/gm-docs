# PipeTraversal Object

### Description

The **PipeTraversal** object is a recordset extension object. Properties
of the **PipeTraversal** object are to make pipe traversal easier and to
require zero knowledge of the specific pipe in order to access its input
recordsets. It also provides a way to get the type of pipe from the
recordset, which in turn can be used to get the pipe itself.

### Remarks

The **PipeTraversal** object is obtained by using the
**GRecordset.GetExtension** method as follows:

Dim PipeTraversalObj As PipeTraversal

Set PipeTraversalObj = GRec.GetExtension(\"PipeTraversal\")

### Disclaimer

The extension is not currently supported by all recordsets, so it could
be that the extension request will fail. Also, even if the extension is
supported, the property to get OriginatingRecordsets may fail if any
recordset in the hierarchy for the query does not support the
PipeTraversal extension.
