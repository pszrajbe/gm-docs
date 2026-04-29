## Spatial Operators for Oracle Native Query {#t131733 .heading2}

When working with a connection to an Oracle database (with Spatial
Cartridge), you can use one of the spatial operators in the following
list.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The spatial operators used by the
Oracle **Native Query** are specific to Oracle Spatial Cartridge and are
different from those used by the **Spatial Query** command.

**Touch**

The boundaries intersect but the interiors do not.

**Disjoint**

The boundaries and interiors do not intersect.

**Overlap Boundary Disjoint**

The interior of one object intersects the boundary and interior of the
other object, but the two do not intersect. This relation occurs, for
example, when a line originates outside a polygon and ends inside that
polygon.

**Overlap Boundary Intersect**

The boundaries and interiors of the two objects intersect.

**Equal**

The two objects have the same boundary and interior.

**Contains**

The interior and boundary of one object are completely contained in the
interior of the other.

**Inside**

The opposite of **Contains**. A **Inside** B implies B **Contains** A.

**Covers**

The interior of one object is completely contained in the interior of
the other, and their boundaries intersect.

**Covered by**

The opposite of **Covers**. A **Covered by** B implies B **Covers** A.

**Any interact**

The objects are non-disjoint. This is the default operator unless there
is a valid session preference.
