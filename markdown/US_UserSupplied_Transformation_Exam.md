# User-Supplied Transformation Examples

Unlike many other GeoMedia Automation examples, the examples for the
IGMUserSuppliedTransformation interface do not illustrate how to call or
use the given property or method. Rather, these examples illustrate how
to implement the interface in a User-Supplied object in a way suitable
for GeoMedia's geodetic transformation objects to use the User-Supplied
object.

These examples illustrate an object which implements a simple datum
transformation. The datum transformation applies constant shifts to
geographic coordinates. The shift values are given to the object via its
**IGMUserSuppliedTransformation.ConfigurationParameters** property.
