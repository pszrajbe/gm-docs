# LibraryStorageService Object

### Description

The **LibraryStorageService** (or **LSS**) copies a GeoWorkspace object
from that source object space to a target library object space.

This object also binds and loads an object instance from a **Library**
object, based on the object bind information (or
[RemoteReferenceMoniker](LB_RemoteReferenceMoniker.htm)). The caller
receives the copy of the object instance loaded, and configures it into
the target object space.

This object also deletes an object instance (identified by the
[RemoteReferenceMoniker](LB_RemoteReferenceMoniker.htm)) from the
**Library**. This delete operation deletes all of those child object
instances from the **Library** for which the object being deleted is the
parent.

Controls the object copy process, such as overriding the existing object
instance with the instance being copied, or appending the object being
copied. The **LSS** object provides the following modes of copy:

1.  Overwrite - The copy process overwrites the state of the object that
    exists in the target space. In the case of copying to the
    **Library**, the **LSS** object deletes the sole child objects of
    the object that exists in the **Library**, and copys the new state.
    This mode has a recursive effect, meaning that any object that
    participates in the reference tree overrides existing instances if
    any are present in the target object space.
2.  Append - The service decorates the name of the object being copied,
    if necessary, so as to avoid a name clash with the existing object
    in the target object space. Append mode also affects the entire
    reference tree of the object being copied. If there exists an object
    instance in the **Library** with the same name, the name of the
    object being copied will be suffixed with a numeric value so to
    resolve the name clash.
3.  Allows the client to configure additional target collections so that
    when making a copy of the (root) object from the library object
    space, the service object adds those additional object instances
    that participate in the reference tree to the appropriate top-level
    collections, if specified. This capability applies only to those
    items which are shared within a GeoWorkspace (for example, queries
    and connections, but not Legends or Styles which are copied).
    However, when copying to a **Library**, the **LSS** object
    automatically updates the top-level collections of the **Library**
    object (of **LibraryConnection**) as needed.

Additionally, the **LSS** object makes appropriate \"fix ups\" so that
the resulting copy object (tree) is functionally complete and compatible
with the target object space.
