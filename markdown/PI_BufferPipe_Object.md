# BufferPipe Object

### Description

The **BufferPipe** pipe takes as input a single input recordset, the
corresponding geometry field name, an input distance or distance field
name, a buffer type, and a distance type. The distance type determines
if a constant distance or a user-specified field is used to obtain the
distance parameter for each buffer. The buffer type determines the type
of buffer that is generated for linear features. The result is a new
output recordset that contains rows of buffers generated from each row
in the input recordset. The rows in the output recordset also contain a
status field and a field that stores the distance value used to generate
the buffer.

The output geometry field contains an area geometry. This area geometry
is the buffer generated from the geometry in the input recordset in the
field specified by the input geometry field name. The output distance
field contains the distance value used to generate the buffer. The
status field is NULL by default. If an error occurs while generating the
buffer, this field will contain a status message describing the error.

### Remarks
