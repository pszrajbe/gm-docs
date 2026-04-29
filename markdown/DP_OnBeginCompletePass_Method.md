# OnBeginCompletePass Method

### Description

The **OnBeginCompletePass** method is called by the custom filter pipe
when a cache hint has been set on one of the output fields. A cache hint
sends a request down to the underlying server to state that one or more
fields for the recordset need to be cached (all rows). These hints allow
the server to optimize its performance by retrieving data in chucks for
the fields requested. These fields are the only fields that can be
accessed. All other fields that are accessed to retrieve their values
will fail. As a result, the **OnBeginCompletePass** method is called to
allow the implementor of the service to set additional hints for fields
that it plans on accessing. If the cache hints are not set on the
additional fields, then when attempting to evaluate a record for
inclusion in the output recordset, the implementor may receive a failure
on the Value property of the field.

### Syntax

ObjectInterface.**OnBeginCompletePass()**

### Elements

**object**

Required. The **IGMCustomFilterService** interface.

### Return Value

None

### Remarks

By not setting the cache hints for the fields used in the
**EvaluateRecord** method, the **EvaluateRecord** may fail depending on
the data server used.
