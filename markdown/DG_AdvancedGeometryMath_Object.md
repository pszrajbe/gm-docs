# AdvancedGeometryMath

### Description

**GeoMathUtilities** is a library of functions that can be used from
languages such as Visual Basic and Visual C++. **GeoMathUtilities**
provides functions commonly used in geometry creation, geometry
placement, geometry editing, geometry validation, geometry manipulation,
and geometric analysis. A wide variety of functions is provided, ranging
from computing the cross product of two vectors, to getting the range of
a geometry, to getting the bisector of an arc, and to determining if a
point is inside a polygon. **GeoMathUtilities** provides a typelib that
can be referenced from Visual Basic that shows how functions can be
called from Visual Basic.

**GeoMathUtilities** is not a service and therefore does not have to be
created in order to be used. For example, in Visual Basic if the
**GeoMathUtilities** typelib is referenced, all of the functions are
immediately callable from that project.

**GeoMathUtilities** uses 3D double precision floating point values to
represent locations (points). A definable tolerance,
*PositionalTolerance,* is provided to show how close to zero a double
precision floating point value must be before it is considered to be
equal to zero. The *PositionalTolerance* value will be used in many of
the functions when comparing two values. If the difference in the values
is less than *PositionalTolerance*, the values will be considered to be
equal. The caller of the library is responsible for setting the
appropriate value for the *PositionalTolerance.*

The library uses Geometry objects, Vector objects, Matrix objects, and
standard types in its Visual Basic accessible function calls. Coordinate
system transformations are not performed in **GeoMathUtilities**.

**GeoMathUtilities** will include both functions and subroutines.
Subroutines will return calculated values via the argument list and an
HRESULT via the call. Returning a bad HRESULT through the call will
result in the ERR being set in VB so that error handling can be
performed correctly. Functions will return a calculated value via the
call and an HRESULT as the last argument in the argument list. Returning
a bad HRESULT in the last argument will result in the ERR being set in
VB so that the caller can automatically branch to the error handling
code. The error description will be set by Visual Basic to 'Automation
Error'. One standard HRESULT will be returned by all
**GeoMathUtilities** functions and subroutines. Therefore, in the error
handler code, the programmer can check for this HRESULT and know to call
the GetLastError function in **GeoMathUtilities**. The GetLastError
function will return all of the same pieces of information that are in
the ERR object in VB.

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

### Remarks
