# ProjSpace Object

### Description

The **ProjSpace** object specifies and retrieves the projection
algorithm used to define the projection reference space within the
**RefSpaceMgr** object. This object also allows modification of the
projection algorithm parameter settings. Properties for the
**ProjSpace** object include the following information about the
projection space:

- The projection algorithm used by the projection space.
- All valid parameter values for the algorithm.

### Remarks

The **ProjSpace** properties either set or return the active projection
algorithm or set or return parameter values for the active projection
algorithm. The projection algorithm is specified with the
[**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property. Most
of the remaining properties set or return algorithm parameter values.

The applicable properties vary for each projection algorithm. Usually
there is just a numeric value property associated with a parameter,
while for some parameters (such as Zone) there is also a corresponding
string property. If a parameter is applicable to a projection algorithm,
its corresponding property (or properties) is pre-loaded to a default
value when the projection algorithm is set. The value can be returned
through the applicable property.

Setting a property varies depending on the active projection algorithm
as follows:

- The property accepts any value that is valid for the data type.
- The property accepts a value within limits (such as setting the
  azimuth angle between 90 and -90 degrees).
- The property changes or is changed by changes to other property values
  (such as the scale reduction factor changing the latitude of true
  scale).
- The property does not accept changes and, thus, retains its preset
  value.

If a property is valid and accepts changes, the modified values remain
until a new projection algorithm is assigned or the current projection
algorithm is reassigned.

If the property is invalid, an error is returned when the property is
referenced.
