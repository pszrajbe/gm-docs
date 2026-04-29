# IsTransformationValid Method

### Description

The **IsTransformationValid** method validates whether a proposed
transformation can be performed by the object. If the transformation is
possible, this method returns a Boolean **True** value. If the
transformation is not possible, this method returns a Boolean **False**
value.

### Syntax

object.**IsTransformationValid(*InputPointType, InputSpaceID,
OutputPointType, OutputSpaceID, IsValid*)**

### Elements

**object**

Required. The **AltCoordSystemPath**, **CoordSystem**,
**DatumTransformation**, **LeastSquares**, or **RefSpaceMgr** object.

**InputPointType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Point type from the *CSPointConstants* enumeration
for the points to transform.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000095.htm) Select to display values for this
argument.

**InputSpaceID**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** A value designating the reference space of the input
points.

**OutputPointType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Point type from the *CSPointConstants* enumeration
for the transformed points.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000095.htm) Select to display values for this
argument.

**OutputSpaceID**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** A value designating the reference space of the output
points.

**IsValid**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Boolean flag indicating if the given transformation
is valid. If this value is **True**, the transformation is valid.

### Remarks

Input and output space identifiers (*InputSpaceID* and *OutputSpaceID*
arguments) are required to uniquely identify the different reference
spaces which may be used by a transformation within an
**AltCoordSystemPath** or **DatumTransformation** object, and with many
uses of the **LeastSquares** object. For these cases, the input and
output reference spaces may have identical point types but reference
different datums, different projection algorithms, or the same
projection algorithm with different parameter values, and so forth.
Therefore, designating the reference spaces with identifiers tells the
**IsTransformationValid** method that the reference spaces differ from
each other.

For the **RefSpaceMgr** and **CoordSystem** objects, the *InputSpaceID*
and *OutputSpaceID* arguments are ignored, but must be present and
should both be set to 1.

For the **AltCoordSystemPath** object, use the value 1 to identify
reference spaces within the coordinate system of the **CoordSystemsMgr**
and the value 2 to identify reference spaces within the alternate
coordinate system.

For the **DatumTransformation** object, when the **Direction** property
is set as *csdtdDatum1toDatum2* the following rules apply: When the
chosen model transforms between horizontal geodetic datums, use the
value 1 to identify the reference space of the Forward Input Space
Geodetic Datum and the value 2 to identify the reference space of the
Forward Output Space Geodetic Datum. When the chosen model transforms
between vertical datums, use the value 1 to identify the reference space
of the Forward Input Space Vertical Datum and the value 2 to identify
the reference space of the Forward Output Space Vertical Datum. When the
**Direction** property is set as *csdtdDatum2toDatum1* reverse the
numbers in the above rules.

For the **LeastSquares** object, the values to use for the
*InputSpaceID* and *OutputSpaceID* arguments are typically the same
values used to define the **InputSpaceID** and **OutputSpaceID**
properties of the **LeastSquares** object. When a **LeastSquares**
object is being used to transform between similar point types across
different reference spaces (as might typically occur with raster or
digitizer board registration, where one transforms from "storage
coordinates" of the raster or digitizer board to "storage coordinates"
of the application workspace), then the two space IDs are different.
When a **LeastSquares** object is being used to transform between
different point types (as might occur if registration was being used to
simulate projection mapping equations), then the two space IDs are
identical.

For the **DatumTransformation** object, which point type combinations
are valid depends on the property settings for the datum transformation
model and the forward input and output geodetic and vertical datums. The
following tables show the valid point type combinations. This assumes
the **InputPointType** and **OutputPointType** have different SpaceIDs.

  --------------------- ----------------------------------------------------- --------------------- -----------------------------
  **ModelTypeVal**      **Geodetic datums**                                   **Vertical datums**   **Point Type Combinations**
  ***csdtBursaWolf***   Either input or output is undefined or user-defined   \[ignored\]           *cspXYZG, cspXYZG*
  ***csdtBursaWolf***   Both input and output are well-defined                Orthometric (both)    *cspLLO, cspLLO*
  ***csdtBursaWolf***   Both input and output are well-defined                Geometric (both)      *cspLLG, cspLLG*
  ***csdtBursaWolf***   Both input and output are well-defined                Unspecified (both)    *cspLLU, cspLLU*
  --------------------- ----------------------------------------------------- --------------------- -----------------------------

\

  ------------------------------------- --------------------- -----------------------------
  **ModelTypeVal**                      **Vertical datums**   **Point Type Combinations**
  ***csdtStandardMolodensky***          Orthometric (both)    *cspLLO, cspLLO*
  ***csdtStandardMolodensky***          Geometric (both)      *cspLLG, cspLLG*
  ***csdtStandardMolodensky***          Unspecified (both)    *cspLLU, cspLLU*
  ***csdtMultipleRegression***          Orthometric (both)    *cspLLO, cspLLO*
  ***csdtMultipleRegression***          Geometric (both)      *cspLLG, cspLLG*
  ***csdtMultipleRegression***          Unspecified (both)    *cspLLU, cspLLU*
  ***csdtUndefined***                   Orthometric (both)    *cspLLO, cspLLO*
  ***csdtUndefined***                   Geometric (both)      *cspLLG, cspLLG*
  ***csdtUndefined***                   Unspecified (both)    *cspLLU, cspLLU*
  ***csdtNADCONforNAD27toNAD83***       Orthometric (both)    *cspLLO, cspLLO*
  ***csdtNADCONforNAD27toNAD83***       Unspecified (both)    *cspLLU, cspLLU*
  ***csdtNADCONforNAD83toHARN***        Orthometric (both)    *cspLLO, cspLLO*
  ***csdtNADCONforNAD83toHARN***        Unspecified (both)    *cspLLU, cspLLU*
  ***csdtCanadianNational***            Orthometric (both)    *cspLLO, cspLLO*
  ***csdtCanadianNational***            Unspecified (both)    *cspLLU, cspLLU*
  ***csdtComplexPolynomial***           Orthometric (both)    *cspENO, cspENO*
  ***csdtComplexPolynomial***           Unspecified (both)    *cspENU, cspENU*
  ***csdt2ndDegConformalPolynomial***   Orthometric (both)    *cspENO, cspENO*
  ***csdt2ndDegConformalPolynomial***   Unspecified (both)    *cspENU, cspENU*
  ***csdt2ndDegGeneralPolynomial***     Orthometric (both)    *cspENO, cspENO*
  ***csdt2ndDegGeneralPolynomial***     Unspecified (both)    *cspENU, cspENU*
  ------------------------------------- --------------------- -----------------------------

\

  ------------------------ -------------------------------------------------------------------------------------------------------------
  **ModelTypeVal**         **Point Type Combinations and Remarks**
  ***csdtVERTCON***        *cspLLO, cspLLO* By definition both vertical datums are orthometric, forward direction is NGVD29 to NAVD88.
  ***csdtNGAEGM***         *cspLLO, cspLLG* By definition forward direction transforms from orthometric to geometric vertical datum.
  ***csdtNGSGEOID***       *cspLLO, cspLLG* By definition forward direction transforms from orthometric to geometric vertical datum.
  ***csdtNGSUSGG***        *cspLLO, cspLLG* By definition forward direction transforms from orthometric to geometric vertical datum.
  ***csdtUserSupplied***   Point types depend upon the user-supplied transformation's capabilities and may change as it is configured.
  ------------------------ -------------------------------------------------------------------------------------------------------------
