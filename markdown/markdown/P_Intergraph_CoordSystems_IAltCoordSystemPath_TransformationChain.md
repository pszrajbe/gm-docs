::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IAltCoordSystemPath[]{#LSTEA4F4C31_0}
  TransformationChain Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Ordered list of
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface references. This chain of transformations exists so that when
the object that implements this
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface also itself implements the
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface, it can use the transformation chain to transform between
reference spaces defined by transformations on the two ends of the
chain.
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
IList<ILinkableTransformation> TransformationChain { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
ReadOnly Property TransformationChain As IList(Of ILinkableTransformation)
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property IList<ILinkableTransformation^>^ TransformationChain {
    IList<ILinkableTransformation^>^ get ();
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract TransformationChain : IList<ILinkableTransformation> with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [IList](https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1){target="_blank"}[]{#LSTEA4F4C31_1}

[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)[]{#LSTEA4F4C31_2}
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
This [TransformationChain]{.selflink} defines and implements a
transformation path between the
[BaseCoordSystem](P_Intergraph_CoordSystems_ICoordSystemsMgr_BaseCoordSystem.htm)
of the
[ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm) which
controls and references the path and some alternate coordinate system
with its set of reference spaces. Thus the first link in the
[TransformationChain]{.selflink} (index zero) is always that
[BaseCoordSystem](P_Intergraph_CoordSystems_ICoordSystemsMgr_BaseCoordSystem.htm).
It is placed at the beginning of the chain automatically by the system.
Each subsequent
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface reference in the chain corresponds to a transformation that
also exists within the
[LinkableTransformationDictionary](P_Intergraph_CoordSystems_IAltCoordSystemPath_LinkableTransformationDictionary.htm).
These subsequent links are added via
[AddChainLink(ILinkableTransformation, Boolean,
CSTransDirectionConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_AddChainLink.htm),
either directly or through chain strengthening by the system. The
transformation chain may be emptied using the list\'s
[Clear[]{#LSTEA4F4C31_3}](https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1.clear#system-collections-generic-icollection-1-clear){target="_blank"}

method.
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
[IAltCoordSystemPath[]{#LSTEA4F4C31_4}](M_Intergraph_CoordSystems_IAltCoordSystemPath_AddChainLink.htm)

AddChainLink(ILinkableTransformation, Boolean,
CSTransDirectionConstants)
:::

::: seeAlsoStyle
[IAltCoordSystemPath[]{#LSTEA4F4C31_5}](M_Intergraph_CoordSystems_IAltCoordSystemPath_RefreshTransformationChain.htm)

RefreshTransformationChain(Boolean)
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
