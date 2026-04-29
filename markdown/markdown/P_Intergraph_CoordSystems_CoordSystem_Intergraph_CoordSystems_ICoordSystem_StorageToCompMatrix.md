::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST4B70FC95_0}
  ICoordSystem[]{#LST4B70FC95_1}
  StorageToCompMatrix Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the transformation from storage coordinates to
computational base coordinates. The 4 x 4 matrix consists of an array of
16 Double values arranged in column-major order.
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
double[] ICoordSystem.StorageToCompMatrix { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property StorageToCompMatrix As Double()
    Implements ICoordSystem.StorageToCompMatrix
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property array<double>^ StorageToCompMatrix {
    array<double>^ get () sealed = ICoordSystem::StorageToCompMatrix::get;
    void set (array<double>^ value) sealed = ICoordSystem::StorageToCompMatrix::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract StorageToCompMatrix : float[] with get, set
private override StorageToCompMatrix : float[] with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: []{#LST4B70FC95_2}

[Double](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}[]{#LST4B70FC95_3}

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LST4B70FC95_4}](P_Intergraph_CoordSystems_ICoordSystem_StorageToCompMatrix.htm)

StorageToCompMatrix\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::: {#ID2RBSection .collapsibleSection}
The following is a definition of computational base coordinates per base
storage type:

**Projected Storage**

::: tableSection
  Storage Coordinate   Definition of the corresponding computational base coordinates
  -------------------- -----------------------------------------------------------------------------------------------------------------------------
  X                    Projected X coordinate in meters.
  Y                    Projected Y coordinate in meters.
  Z                    Height coordinate in meters. The type of height (orthometric, geometric, or unknown) is defined by the height storage type.
:::

**Geographic Storage**

::: tableSection
  Storage Coordinate   Definition of the corresponding computational base coordinates
  -------------------- -----------------------------------------------------------------------------------------------------------------------------
  X                    Longitude coordinate in radians.
  Y                    Latitude coordinate in radians.
  Z                    Height coordinate in meters. The type of height (orthometric, geometric, or unknown) is defined by the height storage type.
:::

**Geocentric Storage**

::: tableSection
  Storage Coordinate   Definition of the corresponding computational base coordinates
  -------------------- ----------------------------------------------------------------
  X                    Geocentric X coordinate in meters.
  Y                    Geocentric Y coordinate in meters.
  Z                    Geocentric Z coordinate in meters.
:::
::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST4B70FC95_5}](P_Intergraph_CoordSystems_ICoordSystem_StorageToPaperScale.htm)

StorageToPaperScale
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST4B70FC95_6}](P_Intergraph_CoordSystems_ICoordSystem_StorageToProjectionScale.htm)

StorageToProjectionScale
:::
:::::::
::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
