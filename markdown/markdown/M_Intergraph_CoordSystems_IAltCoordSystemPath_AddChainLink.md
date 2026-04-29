::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IAltCoordSystemPath[]{#LST1CB2A1D9_0}
  AddChainLink Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Adds an existing linkable transformation to the
[TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm),
which represents an ordered list (or chain) of transformations.

This method may also strengthen the chain when adding the transformation
link to the chain. Strengthening is the automatic addition of one or
more datum transformations between two coordinate systems on different
datums.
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
void AddChainLink(
    ILinkableTransformation chainLink,
    bool strengthen,
    CSTransDirectionConstants strengthenDirection
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub AddChainLink ( 
    chainLink As ILinkableTransformation,
    strengthen As Boolean,
    strengthenDirection As CSTransDirectionConstants
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void AddChainLink(
    ILinkableTransformation^ chainLink, 
    bool strengthen, 
    CSTransDirectionConstants strengthenDirection
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract AddChainLink : 
        chainLink : ILinkableTransformation * 
        strengthen : bool * 
        strengthenDirection : CSTransDirectionConstants -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[chainLink]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST1CB2A1D9_1}](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
    ILinkableTransformation\
    The transformation element being added to the transformation chain.
    This element must already be stored as a transformation within the
    [LinkableTransformationDictionary](P_Intergraph_CoordSystems_IAltCoordSystemPath_LinkableTransformationDictionary.htm).

[strengthen]{.parameter}
:   Type: [System[]{#LST1CB2A1D9_2}](https://docs.microsoft.com/dotnet/api/system.boolean){target="_blank"}
    Boolean\
    Boolean flag dictating whether chain links should be added (if
    possible) between the old last link and this new last link to
    \"strengthen\" the chain. A [true]{.code} value means to strengthen.

[strengthenDirection]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST1CB2A1D9_3}](T_Intergraph_CoordSystems_CSTransDirectionConstants.htm)
    CSTransDirectionConstants\
    Transformation direction in which the algorithm is to determine its
    ability to strengthen the chain transformation. This parameter is
    used if the **strengthen** parameter is [true]{.code}. Currently the
    only strengthening performed by the
    [AddChainLink(ILinkableTransformation, Boolean,
    CSTransDirectionConstants)]{.selflink} method is the addition of one
    or more datum transformation links between two coordinate system
    links. Because all such datum transformations currently available
    are bi-directional and transformation between two coordinate systems
    is also bi-directional, there is typically no difference between
    specifying the forward or inverse direction. Users should specify
    [cstdForward]{.code} for this parameter.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Transformation links accumulate sequentially in the forward direction.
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
[IAltCoordSystemPath
Interface](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IAltCoordSystemPath[]{#LST1CB2A1D9_4}](M_Intergraph_CoordSystems_IAltCoordSystemPath_RefreshTransformationChain.htm)

RefreshTransformationChain(Boolean)
:::

::: seeAlsoStyle
[IAltCoordSystemPath[]{#LST1CB2A1D9_5}](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm)

TransformationChain
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
