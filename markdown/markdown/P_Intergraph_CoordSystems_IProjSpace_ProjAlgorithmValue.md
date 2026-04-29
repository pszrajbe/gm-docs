::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LSTC4281D0F_0}
  ProjAlgorithmValue Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the projection algorithm using a predefined projection
algorithm constant. The projection algorithm may be used by other
interface implementations to transform coordinates between the
geographic and projected reference spaces.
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
CSProjectionAlgorithmConstants ProjAlgorithmValue { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property ProjAlgorithmValue As CSProjectionAlgorithmConstants
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property CSProjectionAlgorithmConstants ProjAlgorithmValue {
    CSProjectionAlgorithmConstants get ();
    void set (CSProjectionAlgorithmConstants value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ProjAlgorithmValue : CSProjectionAlgorithmConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSProjectionAlgorithmConstants](T_Intergraph_CoordSystems_CSProjectionAlgorithmConstants.htm)
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The ellipsoid defined with the
[IGeogSpace](T_Intergraph_CoordSystems_IGeogSpace.htm) interface along
with various projection parameters defined with the
[IProjSpace](T_Intergraph_CoordSystems_IProjSpace.htm) interface are
used by the projection algorithm to transform coordinates between the
geographic and projected reference spaces.

Projection parameter values (such as the geographic coordinates of the
origin) are assigned predefined default values depending on the
specified projection algorithm. The parameter values are available
through corresponding properties. For example, the first standard
parallel parameter is available through the
[StandPar1](P_Intergraph_CoordSystems_IProjSpace_StandPar1.htm)
property.

Each projection algorithm uses some but not all the parameters
associated with properties for the
[IProjSpace](T_Intergraph_CoordSystems_IProjSpace.htm) interface.
Therefore, a property may be applicable for some projection algorithms
but not available for others.

Setting the **ProjAlgorithmValue** or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property to a new algorithm automatically resets all properties valid
for the specified projection algorithm to their preset values.

All values from the
[CSProjectionAlgorithmConstants](T_Intergraph_CoordSystems_CSProjectionAlgorithmConstants.htm)
enumeration are valid. However, the following values set the projection
algorithm to a projection for which all the necessary parameter
properties do not yet exist:
[cspaChamberlinTrimetric](T_Intergraph_CoordSystems_CSProjectionAlgorithmConstants.htm),
[cspaGeneralPerspective](T_Intergraph_CoordSystems_CSProjectionAlgorithmConstants.htm),
[cspaObliqueLambert](T_Intergraph_CoordSystems_CSProjectionAlgorithmConstants.htm),
[cspaSpaceObliqueMercator](T_Intergraph_CoordSystems_CSProjectionAlgorithmConstants.htm),
and
[cspaSpaceObliqueMercatorPS](T_Intergraph_CoordSystems_CSProjectionAlgorithmConstants.htm).
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IProjSpace Interface](T_Intergraph_CoordSystems_IProjSpace.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTC4281D0F_1}](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)

ProjAlgorithmString
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTC4281D0F_2}](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmStrings.htm)

ProjAlgorithmStrings
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
