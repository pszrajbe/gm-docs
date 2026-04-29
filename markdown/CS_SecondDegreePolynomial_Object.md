# SecondDegreePolynomial Object

### Description

The **SecondDegreePolynomial** object defines parameters for the 2nd
Degree Conformal Polynomial and 2nd Degree (Standard) Polynomial datum
transformation models. This models define a 2nd degree conformal or 2nd
degree general polynomial transformation between projection coordinates
of systems on two different datums.

Properties for the **SecondDegreePolynomial** object provide the
definition or retrieval of the following information:

- Two shift parameters (ForwardInputSpaceXofOrig and
  ForwardInputSpaceYofOrig).
- Two scale parameters (XNormalizationFactor and YNormalizationFactor).
- Input and output units of the transformation (ModelForwardInputUnitID
  and ModelForwardOutputUnitID).
- 6 or 12 polynomial coefficients (Coefficients).

### Remarks

A 2nd Degree Conformal Polynomial is achieved by supplying an array of 6
polynomial coefficients. A 2nd Degree (General) Polynomial is achieved
by supplying an array of 12 polynomial coefficients.

Equations:

2nd Degree Comformal Polymonial

![](CS_00000039.gif){border="0" width="233" height="21"}

![](CS_00000040.gif){border="0" width="231" height="21"}

2nd Degree (General) Polymonial

![](CS_00000041.gif){border="0" width="221" height="21"}

![](CS_00000042.gif){border="0" width="215" height="21"}

where

![](CS_00000043.gif){border="0" width="80" height="39"}

![](CS_00000044.gif){border="0" width="75" height="41"}

![](CS_00000045.gif){border="0" width="241" height="19"}

![](CS_00000046.gif){border="0" width="256" height="20"}

![](CS_00000047.gif){border="0" width="264" height="20"}

![](CS_00000048.gif){border="0" width="187" height="20"}

![](CS_00000049.gif){border="0" width="227" height="19"}

![](CS_00000050.gif){border="0" width="236" height="20"}

![](CS_00000051.gif){border="0" width="545" height="19"}

![](CS_00000052.gif){border="0" width="543" height="19"}
