::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IAltCoordSystemPath[]{#LST24553F0E_0}
  RefreshTransformationChain Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Refreshes the
[TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm)
that was previously built using one or more calls to
[AddChainLink(ILinkableTransformation, Boolean,
CSTransDirectionConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_AddChainLink.htm).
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
void RefreshTransformationChain(
    bool rebuildStrengthening
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub RefreshTransformationChain ( 
    rebuildStrengthening As Boolean
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void RefreshTransformationChain(
    bool rebuildStrengthening
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract RefreshTransformationChain : 
        rebuildStrengthening : bool -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[rebuildStrengthening]{.parameter}
:   Type: [System[]{#LST24553F0E_1}](https://docs.microsoft.com/dotnet/api/system.boolean){target="_blank"}
    Boolean\
    Boolean flag dictating whether or not intermediate links in the
    [TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm)
    should be deleted and replaced with new links to correctly
    strengthen the transformation chain.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
A
[TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm)
needs to be refreshed when a link on either end of the chain has been
edited in-place. In the case of minor changes to the end-links, such as
changing the value of a projection parameter for a coordinate system,
the chain may require only minor internal updates. However, more
significant changes, such as a change in either geodetic or vertical
datum, require corresponding significant work on the chain. The
**rebuildStrengthening** parameter allows the caller to specify that
this significant work must be done. This rebuilding is analagous to
deleting the entire chain and then re-adding the final link with the
strengthening option enabled.

The implementation may place limits on what types of chain
transformations it can refresh and what rebuilding it performs. For this
assembly, the following limits apply:

- When the **rebuildStrengthening** parameter is [false]{.code}, the
  internal pathways will be updated and nothing more. This will be done
  for all transformation chains.
- When the **rebuildStrengthening** parameter is [true]{.code}, the
  transformation chain will be examined further. If the ending link\'s
  [Type](P_Intergraph_CoordSystems_ILinkableTransformation_Type.htm) is
  not [cstlCoordSystem]{.code} or if any intermediate link\'s
  [Type](P_Intergraph_CoordSystems_ILinkableTransformation_Type.htm) is
  not [cstlDatumTransformation]{.code} then an exception will be thrown
  and the transformation chain will not be altered in any way.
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
[IAltCoordSystemPath[]{#LST24553F0E_2}](M_Intergraph_CoordSystems_IAltCoordSystemPath_AddChainLink.htm)

AddChainLink(ILinkableTransformation, Boolean,
CSTransDirectionConstants)
:::

::: seeAlsoStyle
[IAltCoordSystemPath[]{#LST24553F0E_3}](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm)

TransformationChain
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
