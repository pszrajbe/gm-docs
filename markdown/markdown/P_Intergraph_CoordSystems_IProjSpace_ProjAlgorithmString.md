::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LST19610C3F_0}
  ProjAlgorithmString Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the projection algorithm using a character string from a
standard list of projection algorithm string names. The projection
algorithm may be used by other interface implementations to transform
coordinates between the geographic and projected reference spaces.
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
string ProjAlgorithmString { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property ProjAlgorithmString As String
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property String^ ProjAlgorithmString {
    String^ get ();
    void set (String^ value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ProjAlgorithmString : string with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
When using the **ProjAlgorithmString** property to set the projection
algorithm, the string assigned to this property must be an alpha-numeric
character string that matches one of those within the
[ProjAlgorithmStrings](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmStrings.htm)
collection. The **ProjAlgorithmString** property and the
[ProjAlgorithmStrings](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmStrings.htm)
collection currently do not support internationalization.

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

Setting the
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or **ProjAlgorithmString** property to a new algorithm automatically
resets all properties valid for the specified projection algorithm to
their preset values.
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
[IProjSpace[]{#LST19610C3F_1}](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmStrings.htm)

ProjAlgorithmStrings
:::

::: seeAlsoStyle
[IProjSpace[]{#LST19610C3F_2}](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)

ProjAlgorithmValue
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
