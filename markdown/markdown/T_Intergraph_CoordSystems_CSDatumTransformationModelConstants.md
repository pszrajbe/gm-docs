::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSDatumTransformationModelConstants Enumeration                     |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSDatumTransformationModelConstants** enumeration is used with the
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface\'s
[ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm)
property as the list of available datum transformation models.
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
public enum CSDatumTransformationModelConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSDatumTransformationModelConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSDatumTransformationModelConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSDatumTransformationModelConstants
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

::::: {#enumerationSection}
::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Members]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
      Member name                                  Value   Description
  --- -------------------------------------------- ------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      [csdtUndefined]{.selflink}                   0       Undefined model.
      [csdtBursaWolf]{.selflink}                   1       Bursa-Wolf. Uses seven user-definable parameters applied to geocentric coordinates. Geographic coordinates may also be used with this model when the forward input and output geodetic datums fully define the two reference ellipsoids.
      [csdtMultipleRegression]{.selflink}          2       Multiple Regression. Uses pre-defined polynomials applied to geographic coordinates. Different sets of coefficients are defined for a list of specific areas.
      [csdtNADCONforNAD27toNAD83]{.selflink}       3       NADCON North American Datum 1927 to North American Datum 1983 (NGS Version 2.10). Adjusts geographic coordinates using interpolation within grids supplied by the U.S. National Geodetic Survey (NGS).
      [csdtStandardMolodensky]{.selflink}          4       Molodensky (standard). Adjusts geographic coordinates using three geocentric shift parameters. When the forward input and output geodetic datums do not fully define the two reference ellipsoids, additional parameters are required.
      [csdtComplexPolynomial]{.selflink}           5       Complex Polynomial. Applies a combined grid/datum transformation between grid coordinates of specific local coordinate systems and projection coordinates of specific mapping coordinate systems. Different sets of coefficients are defined for a list of specific areas.
      [csdt2ndDegConformalPolynomial]{.selflink}   6       Second Degree Conformal Polynomial. Applies a 2nd degree conformal polynomial between projection coordinates on two different datums.
      [csdt2ndDegGeneralPolynomial]{.selflink}     7       2nd Degree (General) Polynomial. Applies a general 2nd degree polynomial between projection coordinates on two different datums.
      [csdtCanadianNational]{.selflink}            8       Canadian National Transformation version 2.0 (NTv2). Adjusts geographic coordinates using interpolation within grids. Authorities in several nations now supply such grids for their respective areas.
      [csdtNADCONforNAD83toHARN]{.selflink}        9       NADCON North American Datum 1983 to High Accuracy Reference Network (NGS Version 2.10). Adjusts geographic coordinates using interpolation within grids supplied by the U.S. National Geodetic Survey (NGS).
      [csdtUserSupplied]{.selflink}                10      User-supplied. Transforms coordinates using a program supplied by the user. The program must implement the IGMUserSuppliedTransformation interface.
      [csdtVERTCON]{.selflink}                     11      VERTCON (NGS Version 2.10). Transforms height values between the National Geodetic Vertical Datum 1929 and North American Vertical Datum 1988 using interpolation within grids supplied by the U.S. National Geodetic Survey (NGS).
      [csdtNGAEGM]{.selflink}                      12      NGA Earth Gravitational Model (EGM96). Transforms height values between the EGM96 (orthometric) and Ellipsoid (geometric) vertical datums using interpolation within a grid supplied by the U.S. National Geospatial-Intelligence Agency (NGA).
      [csdtNGSGEOID]{.selflink}                    13      NGS GEOID. Transforms height values between the North American Vertical Datum 1988 (orthometric) and Ellipsoid (geometric) vertical datums using interpolation within a grid supplied by the U.S. National Geodetic Survey (NGS). This is based on a hybrid geoid model.
      [csdtNGSUSGG]{.selflink}                     14      NGS Gravimetric Geoid. Transforms height values between the United States Gravimetric Geoid (orthometric) and Ellipsoid (geometric) vertical datums using interpolation within a grid supplied by the U.S. National Geodetic Survey (NGS). This is based on a gravimetric geoid model.
      [csdtMolodenskyBadekas]{.selflink}           15      Molodensky-Badekas 10-parameter model. Formula applies to geocentric coordinates and in OGP/EPSG terms uses Coordinate Frame Rotation. Geographic coordinates may also be used with this model when the forward input and output geodetic datums fully define the two reference ellipsoids. Formula used derives from U.S. National Geospatial-Intelligence Agency formula; parameters for OGP/EPSG formula may be used with adjustment.
      [csdtGeneralGriddedGeoidShift]{.selflink}    16      General Gridded Geoid Shift. Transforms height values between various geoid models (orthometric) and Ellipsoid (geometric) vertical datums using interpolation within a grid. Grid file is indexed via geographic coordinates. Grid file name and format are supplied as parameters.
:::
:::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
