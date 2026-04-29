# OnEndCompletePass Method

### Description

The **OnEndCompletePass** method is called by the custom filter pipe
when all cache hints on the output fields have been released. A cache
hint sends a request down to the underlying server to state that one or
more fields for the recordset need to be cached (all rows). These hints
allow the server to optimize its performance by retrieving data in
chucks for the fields requested. These fields are the only fields that
can be accessed. All other fields that are accessed to retrieve their
values will fail. As a result, the **OnEndCompletePass** method is
called to allow the implementor of the service to release any cache
hints that may have been set. If the cache hints are not removed, then
the recordset will only be able to access the fields that have the cache
hint set.

### Syntax

ObjectInterface.**OnEndCompletePass()**

### Elements

**object**

Required. The **IGMCustomFilterService** interface.

### Return Value

None

### Remarks

By not releasing the cache hints, users of the recordset may not be able
to access all the fields for a particular data server.
