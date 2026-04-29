# TopoGeometeryPipe

The **TopoGeometryPipe** object takes as input one recordset and
corresponding geometry field name, and output type mask, an output type
field name, an output feature count fieldname, and an output geometry
field name.  The input recordset provides the geometry to be broken into
topological components (topologized). The output type mask indicates
whether the user wants edges, faces, nodes, or a combination of
topologies output. The result is in output recordset containing a field
for the topologized geometries requested with a corresponding topology
type field and a feature count field.

[Typelib: ]{style="font-weight: bold;"}PPipe  [ProgID:
]{style="font-weight: bold;"}GeoMedia.TopoGeometryPipe

  ----------------------------- ------------ -----
  Properties:                                 
  InputGeometryFieldName        String       r/w
  InputRecordset                GRecordset   r/w
  OutputFeatureCountFieldName   String       r/w
  OuputGeometryFieldName        String       r/w
  OutputRecordset               GRecordset   r
  OutputTypeFieldName           String       r/w
  OutputTypes                   Long         r/w
  ----------------------------- ------------ -----

 
