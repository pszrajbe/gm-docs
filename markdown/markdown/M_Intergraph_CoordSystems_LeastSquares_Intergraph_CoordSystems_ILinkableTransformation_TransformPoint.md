::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LST4E91B262_0}
  ILinkableTransformation[]{#LST4E91B262_1}
  TransformPoint Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Transforms a single point between different reference spaces according
to the capabilities of the given interface implementation and the
method\'s parameters.
:::

**Namespace:**
 [Intergraph.CoordSystems](N_Intergraph_CoordSystems.htm)\
**Assembly:**  Intergraph.CoordSystems (in Intergraph.CoordSystems.dll)
Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID1RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID1RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID1RB', event)"
tabindex="0"}
:::

:::::::::::::::: {#ID1RBSection .collapsibleSection}
::::::::::::::: codeSnippetContainer
::::::: codeSnippetContainerTabs
::: {#ID0EDCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID0EDCA','cs','1','4');return false;"}
:::

::: {#ID0EDCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID0EDCA','vb','2','4');return false;"}
:::

::: {#ID0EDCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID0EDCA','cpp','3','4');return false;"}
:::

::: {#ID0EDCA_tab4 .codeSnippetContainerTab}
[F#](#){onclick="javascript:ChangeTab('ID0EDCA','fs','4','4');return false;"}
:::
:::::::

::::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID0EDCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID0EDCA');return false;"}
:::
::::

::: {#ID0EDCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
void ILinkableTransformation.TransformPoint(
    CSPointConstants inputPointType,
    int inputSpaceID,
    CSPointConstants outputPointType,
    int outputSpaceID,
    ref double x,
    ref double y,
    ref double z
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub TransformPoint ( 
    inputPointType As CSPointConstants,
    inputSpaceID As Integer,
    outputPointType As CSPointConstants,
    outputSpaceID As Integer,
    ByRef x As Double,
    ByRef y As Double,
    ByRef z As Double
) Implements ILinkableTransformation.TransformPoint
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void TransformPoint(
    CSPointConstants inputPointType, 
    int inputSpaceID, 
    CSPointConstants outputPointType, 
    int outputSpaceID, 
    double% x, 
    double% y, 
    double% z
) sealed = ILinkableTransformation::TransformPoint
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract TransformPoint : 
        inputPointType : CSPointConstants * 
        inputSpaceID : int * 
        outputPointType : CSPointConstants * 
        outputSpaceID : int * 
        x : float byref * 
        y : float byref * 
        z : float byref -> unit 
private override TransformPoint : 
        inputPointType : CSPointConstants * 
        inputSpaceID : int * 
        outputPointType : CSPointConstants * 
        outputSpaceID : int * 
        x : float byref * 
        y : float byref * 
        z : float byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[inputPointType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST4E91B262_2}](T_Intergraph_CoordSystems_CSPointConstants.htm)
    CSPointConstants\
    Point type from the
    [CSPointConstants](T_Intergraph_CoordSystems_CSPointConstants.htm)
    enumeration for the point to transform.

[inputSpaceID]{.parameter}
:   Type: [System[]{#LST4E91B262_3}](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}
    Int32\
    Value designating the reference space of the input point.

[outputPointType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST4E91B262_4}](T_Intergraph_CoordSystems_CSPointConstants.htm)
    CSPointConstants\
    Point type from the
    [CSPointConstants](T_Intergraph_CoordSystems_CSPointConstants.htm)
    enumeration for the transformed point.

[outputSpaceID]{.parameter}
:   Type: [System[]{#LST4E91B262_5}](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}
    Int32\
    Value designating the reference space of the output point.

[x]{.parameter}
:   Type: [System[]{#LST4E91B262_6}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST4E91B262_7}
    \
    On input, the X coordinate value of the point to be transformed. On
    output, the transformed X coordinate value.

[y]{.parameter}
:   Type: [System[]{#LST4E91B262_8}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST4E91B262_9}
    \
    On input, the Y coordinate value of the point to be transformed. On
    output, the transformed Y coordinate value.

[z]{.parameter}
:   Type: [System[]{#LST4E91B262_10}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST4E91B262_11}
    \
    On input, the Z coordinate value of the point to be transformed. On
    output, the transformed Z coordinate value.

#### Implements {#implements .subHeading}

[ILinkableTransformation[]{#LST4E91B262_12}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,
Double[]{#LST4E91B262_13}

, Double[]{#LST4E91B262_14}

, Double[]{#LST4E91B262_15}

)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::: {#ID2RBSection .collapsibleSection}
Input and output space identifiers (**inputSpaceID** and
**outputSpaceID** parameters) are required to uniquely identify the
different reference spaces when the
[Type](P_Intergraph_CoordSystems_ILinkableTransformation_Type.htm)
transformations implemented are [cstlAltCoordSystemPath]{.code} or
[cstlDatumTransformation]{.code} type transformations, and with many
[cstlLeastSquares]{.code} type transformations. For these cases, the
input and output reference spaces may have identical point types but
reference different datums, different projection algorithms, or the same
projection algorithm with different parameter values, and so forth.
Therefore, designating the reference spaces with identifiers tells the
**TransformPoint** method that the reference spaces differ from each
other.

For [cstlReferenceSpaceMgr]{.code} and [cstlCoordinateSystem]{.code}
type transformations, the **inputSpaceID** and **outputSpaceID**
parameters are ignored but must be present and should both be set to 1.

For [cstlAltCoordSystemPath]{.code} type transformations, use the value
1 to identify reference spaces within the base coordinate system of the
[ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm) and
the value 2 to identify reference spaces within the alternate coordinate
system.

For [cstlDatumTransformation]{.code} type transformations, when the
[Direction](P_Intergraph_CoordSystems_IDatumTransformation_Direction.htm)
property is set as [csdtdDatum1toDatum2]{.code} the following rules
apply:

- When the chosen model transforms between horizontal geodetic datums,
  use the value 1 to identify the reference space of the Forward Input
  Space Geodetic Datum and the value 2 to identify the reference space
  of the Forward Output Space Geodetic Datum.
- When the chosen model transforms between vertical datums, use the
  value 1 to identify the reference space of the Forward Input Space
  Vertical Datum and the value 2 to identify the reference space of the
  Forward Output Space Vertical Datum.

When the
[Direction](P_Intergraph_CoordSystems_IDatumTransformation_Direction.htm)
property is set as [csdtdDatum2toDatum1]{.code} reverse the numbers in
the above rules.

For [cstlLeastSquares]{.code} type transformations, the values of the
**inputSpaceID** and **outputSpaceID** parameters are typically the same
values used to define the
[InputSpaceID](P_Intergraph_CoordSystems_ILeastSquares_InputSpaceID.htm)
and
[OutputSpaceID](P_Intergraph_CoordSystems_ILeastSquares_OutputSpaceID.htm)
properties of the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface.
When a [cstlLeastSquares]{.code} type transformation is used to
transform between similar point types across different reference spaces
(as might typically occur with raster or digitizer board registration,
where one transforms from \"storage coordinates\" of the raster or
digitizer board to \"storage coordinates\" of the application
workspace), then the two space IDs are different. When a
[cstlLeastSquares]{.code} type transformation is used to transform
between different point types (as might occur if registration is used to
simulate projection mapping equations), then the two space IDs are
identical.

For [cstlDatumTransformation]{.code} type transformations, which point
type combinations are valid depends on the current datum transformation
model and the forward input and output geodetic and vertical datums. The
following tables show the valid point type combinations. This assumes
the **inputPointType** and **outputPointType** refer to reference spaces
having different spaceIDs.

::: tableSection
  ModelTypeValue   Geodetic Datums                                       Vertical Datums      Point Type Combinations
  ---------------- ----------------------------------------------------- -------------------- -------------------------
  csdtBursaWolf    Either input or output is undefined or user-defined   \[ignored\]          cspXYZG, cspXYZG
  csdtBursaWolf    Both input and output are well-defined                Orthometric (both)   cspLLO, cspLLO
  csdtBursaWolf    Both input and output are well-defined                Geometric (both)     cspLLG, cspLLG
  csdtBursaWolf    Both input and output are well-defined                Unspecified (both)   cspLLU, cspLLU
:::

::: tableSection
  ModelTypeValue                  Vertical Datums      Point Type Combinations
  ------------------------------- -------------------- -------------------------
  csdtStandardMolodensky          Orthometric (both)   cspLLO, cspLLO
  csdtStandardMolodensky          Geometric (both)     cspLLG, cspLLG
  csdtStandardMolodensky          Unspecified (both)   cspLLU, cspLLU
  csdtMultipleRegression          Orthometric (both)   cspLLO, cspLLO
  csdtMultipleRegression          Geometric (both)     cspLLG, cspLLG
  csdtMultipleRegression          Unspecified (both)   cspLLU, cspLLU
  csdtUndefined                   Orthometric (both)   cspLLO, cspLLO
  csdtUndefined                   Geometric (both)     cspLLG, cspLLG
  csdtUndefined                   Unspecified (both)   cspLLU, cspLLU
  csdtNADCONforNAD27toNAD83       Orthometric (both)   cspLLO, cspLLO
  csdtNADCONforNAD27toNAD83       Unspecified (both)   cspLLU, cspLLU
  csdtNADCONforNAD83toHARN        Orthometric (both)   cspLLO, cspLLO
  csdtNADCONforNAD83toHARN        Unspecified (both)   cspLLU, cspLLU
  csdtCanadianNational            Orthometric (both)   cspLLO, cspLLO
  csdtCanadianNational            Unspecified (both)   cspLLU, cspLLU
  csdtComplexPolynomial           Orthometric (both)   cspENO, cspENO
  csdtComplexPolynomial           Unspecified (both)   cspENU, cspENU
  csdt2ndDegConformalPolynomial   Orthometric (both)   cspENO, cspENO
  csdt2ndDegConformalPolynomial   Unspecified (both)   cspENU, cspENU
  csdt2ndDegGeneralPolynomial     Orthometric (both)   cspENO, cspENO
  csdt2ndDegGeneralPolynomial     Unspecified (both)   cspENU, cspENU
:::

::: tableSection
  ModelTypeValue     Point Type Combinations and Remarks
  ------------------ --------------------------------------------------------------------------------------------------------------
  csdtVERTCON        cspLLO, cspLLO. By definition both vertical datums are orthometric, forward direction is NGVD29 to NAVD88.
  csdtNGAEGM         cspLLO, cspLLG. By definition forward direction transforms from orthometric to geometric vertical datum.
  csdtNGSGEOID       cspLLO, cspLLG. By definition forward direction transforms from orthometric to geometric vertical datum.
  csdtNGSUSGG        cspLLO, cspLLG. By definition forward direction transforms from orthometric to geometric vertical datum.
  csdtUserSupplied   Point types depend upon the user-supplied transformation\'s capabilities and may change as it is configured.
:::
::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST4E91B262_16}](P_Intergraph_CoordSystems_ILeastSquares_InputPointType.htm)

InputPointType
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST4E91B262_17}](P_Intergraph_CoordSystems_ILeastSquares_InputSpaceID.htm)

InputSpaceID
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST4E91B262_18}](P_Intergraph_CoordSystems_ILeastSquares_OutputPointType.htm)

OutputPointType
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST4E91B262_19}](P_Intergraph_CoordSystems_ILeastSquares_OutputSpaceID.htm)

OutputSpaceID
:::

::: seeAlsoStyle
[ILinkableTransformation[]{#LST4E91B262_20}](M_Intergraph_CoordSystems_ILinkableTransformation_IsTransformationValid.htm)

IsTransformationValid(CSPointConstants, Int32, CSPointConstants, Int32)
:::

::: seeAlsoStyle
[ILinkableTransformation[]{#LST4E91B262_21}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,
[]{#LST4E91B262_22}

Double[]{#LST4E91B262_23}

[]{#LST4E91B262_24}

)
:::

::: seeAlsoStyle
[ILinkableTransformation[]{#LST4E91B262_25}](P_Intergraph_CoordSystems_ILinkableTransformation_Type.htm)

Type
:::
::::::::::::
:::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
