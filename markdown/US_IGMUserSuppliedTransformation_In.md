# IGMUserSuppliedTransformation Interface

### Description

The **IGMUserSuppliedTransformation** interface supports coordinate
transformation where the algorithm is defined and implemented external
to GeoMedia. The interface is currently used by GeoMedia to support
user-supplied datum transformations. Third parties wishing to support a
user-supplied transformation must do so by creating an object which
fully implements this interface. The **IGMUserSuppliedTransformation**
interface is designed such that it can be supported by VB as well as
VC++ code.

When implemented in a user object, the lone property of the
**IGMUserSuppliedTransformation** interface is the means by which the
user object may be configured.

When implemented in a user object, the methods for the
**IGMUserSuppliedTransformation** interface are the means by which the
user object informs a caller of what transformations it can perform and
actually transforms coordinates.

### Remarks

When designing an implementation of this interface in support of
user-supplied datum transformation in GeoMedia it is recommended that if
the implementation is capable of performing different types of
transformations that the object should be made configurable so that the
different capabilities may be selected by the object\'s runtime
configuration. When a user-supplied datum transformation\'s capabilities
are selectable by its configuration this allows maximum flexibility for
referencing the various transformations from the automatic datum
transformation configuration capability configured in the autodt.ini
configuration file.
