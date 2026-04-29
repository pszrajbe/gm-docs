# OutputRecordset Property

### Description

The **OutputRecordset** property is read by the container to retrieve
the recordset to be processed. If this property is set by the container,
the existing pipe is set up for editing. The only edit allowed is the
definition or modification of an attribute filter.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **GMFeatureComboboxInput** object.

### DataType

Read-write **GRecordset** object

### Remarks

During a Get operation:

- The *FilterRequired* flag controls if a recordset is generated. When
  set to True, a recordset is generated only if an attribute filter is
  specified. Without an attribute filter, nothing is returned. When set
  to False, a recordset is generated whether an attribute filter is
  specified or not.

When a recordset is being generated:

- If a filter is not specified, the control simply returns the original
  recordset. For a feature class, the **OriginatingPipe** from the
  selected feature class is returned. For a query, the selected query's
  recordset is returned.
- If a filter is specified, the control creates the appropriate pipe
  sequence. For a feature class, the attribute filter is applied to a
  new **OriginatingPipe** from the selected feature class and returned.
  For a query, an **AttributeFilterPipe** with the appropriate attribute
  filter is applied to the query's recordset.

During a Set operation:

- The control is set up in edit mode to allow the editing of the
  attribute filter on the existing pipe. In this mode, the input feature
  cannot be modified.
- The control's membership notification scheme is as follows:
  - Apply the changed attribute filter to the existing pipe
    (**OriginatingPipe.Filter** or **AttributeFilterPipe.Filter**).
  - Close the recordset of the existing pipe and invoke the **Reopen**
    method on the "Notification" extension of the existing pipe (either
    **OriginatingPipe** or **AttributeFilterPipe**).
