# LeastSquaresObservation Constants

### Description

The **LeastSquaresObservationConstants** enumeration is used with the
**Observation.Type** property as the list of options available for
specifying the observation type.

**Constant Value Meaning**

*cslsoCheckPoint* 0 The observation is not used to calculate the least
squares transformation. However, statistics such as residuals may still
be obtained regarding the observation, which may prove useful in
checking that the transformation performs as desired.

***cslsoControlPoint*** 1 The observation is used to calculate the least
squares transformation. Statistics such as residuals are also available.
