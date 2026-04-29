# Indices Property

### Description

The **Indices** property specifies which vertices in a geometry are
affected by the edit. The values indicate the vertices to edit (either
the verticies of a geometry, an individual text point geometry in a text
collection, or a point geometry in a colection), where to insert a
vertex, how to reorder components, and so forth. The **Indices**
collection contains values of type Long. The collection is created by
the Advisor, and its contents are modified by the object that invoked
the event handler.

### Syntax

object.**Indices**

### Elements

**object**

Required. The **CustomEditGeometryAdvisor** object.

### DataType

Read-Only **GMCollection**

### Remarks

There is no default value. See
[EditGeometryTypeConstants](DG_EditGeometryTypeConstants.htm) for
details.
