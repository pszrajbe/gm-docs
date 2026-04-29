# GraphicsTextPipe Object

### Description

The **GraphicsTextPipe** object generates text point geometries for each
point geometry contained in an input recordset. It then places the
resulting text point geometries in an output recordset. The text point
geometries are dynamically associated with their respective geometries,
and can consist of a combination of attribute-based content and constant
text.

Properties for the **GraphicsTextPipe** object provide the following
controls:

- Specify the input recordset containing the geometries for which to
  generate text point geometries.
- Specify the field containing the specific geometries within the
  recordset.
- Specify the field in the output recordset to contain the new text
  point geometries.
- Generate an output recordset containing all original fields along with
  the newly created text point geometries.
- Specify the content of the text point geometry's text using attribute
  values and constant text strings.
- Specify how the text point geometries are aligned in relation to their
  respective features.
- Specify whether oriented points passed into the pipe retain their
  orientation as they are output.

### Remarks

The **GraphicsTextPipe** object retains all original fields in the input
recordset. When it creates an output recordset, the field designated by
the **OutputGeometryFieldName** property is appended. This field
contains the text point geometries.

**Note**: The input recordset must contain point geometry.
