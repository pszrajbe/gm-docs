# AdvancedGeoMathService Object

### Description

The **GeoMathServices** and **AdvancedGeoMathServices** objects provide
interfaces to the GeoMath and Advanced GeoMath libraries, respectively,
that are callable from the .NET CLR. The existing GeoMath and
AdvancedGeoMath Utilities contain essentially global functions that do
not belong to any class. As such, they do not work with, the .NET
Interop layer. The **GeoMathServices** and **AdvancedGeoMathServices**
objects provide .NET-callable versions of the GeoMath and Advanced
GeoMath utilities, respectively.

The GeoMathServices objects permit access to these module functions from
the .NET CLR by implementing .NET-compatible COM classes whose methods
are wrappers for the existing module functions. VB.NET code goes through
the Interop layer to get to these wrapper classes. The wrapper classes
then call the global functions of the existing GeoMath and Advanced
GeoMath libraries.

Each wrapper method performs the following operations:

- Load the required DLL (PGeoMath or PAdvGMth) if it has not yet been
  loaded. Raise an exception and return if the DLL cannot be loaded.
- Obtain a pointer to the required function if it has not yet been done.
  Raise an exception and return if the function pointer cannot be
  obtained.
- Call the function.

### Remarks on Arc Interpretation

Prior to GeoMedia 6.0, the definition of an arc geometry within the GDO
specification permitted alternate interpretations for any arc not flat
in the X-Y plane. GeoMedia during this time has interpreted arcs using a
"mechanical design" approach in which the arcs are assumed to be
circular in the plane of the arc (i.e. the plane perpendicular to the
normal vector), rather than a "GIS" approach in which the arcs are
assumed to be circular in the X-Y plane. Beginning with 6.0, the GDO
specification has been refined to clarify that arcs are always
considered circular in the X-Y plane, and GeoMedia now embraces this
interpretation as well.
