# Feature Model Interfaces

This section describes the basic set of interfaces that must be
implemented by the object hierarchy to create the Advanced Feature
Model. At the top of the object hierarchy is the feature model object.
The feature model object provides information about one GeoMedia AFM
metadata storage. It also provides access to other feature model
objects. The basic set of feature model objects is the feature class
objects. Every feature class specifies its definition and may be bound
to data. The feature class definition defines a logical view to the
data. When the data is bound to the feature class, it becomes a physical
view to the data.
