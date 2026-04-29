# SpatialFilterPipe Object

### Description

The **SpatialFilterPipe** provides automation for filtering spatial
feature data based on a spatial filter geometry and an operator. The
inputs for this pipe are **SpatialFilter**, **SpatialOperator**,
**InputGeometryFieldName**, and **InputRecordset**. Geometries contained
in the specified field (**InputGeometryFieldName**) of the
**InputRecordset** are filtered, based on the **SpatialFilter** and the
**SpatialOperator** property values.

### Remarks

The object supports a common interface for persistence, input
validation, and record filtering. The input recordset is used as a
building block for the output recordset. All fields on the input
recordset get carried to the output recordset. The result is an output
recordset that contains a subset of the original input recordset
records.
