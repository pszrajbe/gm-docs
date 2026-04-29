# TopoGeometryPipe Object

### Description

This pipe takes as input one recordset and a corresponding geometry
field name, an output type mask, an output type field name, an output
feature count field name, and an output geometry field name. The input
recordset provides the geometry to be broken into topological components
(topologized). The output type mask indicates whether the user wants
edges, faces, nodes, or a combination of topologies output. The result
is an output recordset that contains a field for the topologized
geometries requested with a corresponding topology type field and a
feature count field.
