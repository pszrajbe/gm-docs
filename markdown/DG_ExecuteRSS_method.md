# Execute Method

### Description

The **Execute** method exports the attributes and geometry of the
**InputRecordsets** to the target that is specified in the
**OutputDataTarget** property, in the order in which the recordsets
appear in the collection.

### Syntax

object.**Execute**

### Elements

**object**

Required. The **ExportToGeoRSSService** object.

### Remarks

Before calling this method, the **InputRecordsets**,
**OutputDataTarget**, and **SRSNameAttribute** properties must be set.
The process can be interrupted using the **RecordProcessed** event. When
the export operation is interrupted, the service completes the export of
the current record being processed, and generates the output GeoRSS GML
data before it stops execution.
