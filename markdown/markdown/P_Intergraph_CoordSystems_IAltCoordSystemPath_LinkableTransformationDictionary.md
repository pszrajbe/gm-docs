::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IAltCoordSystemPath[]{#LST30E5BD9A_0}
  LinkableTransformationDictionary Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Dictionary of named
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface references. Each such interface is supported by a particular
type of transformation-capable object.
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
IDictionary<string, ILinkableTransformation> LinkableTransformationDictionary { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
ReadOnly Property LinkableTransformationDictionary As IDictionary(Of String, ILinkableTransformation)
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property IDictionary<String^, ILinkableTransformation^>^ LinkableTransformationDictionary {
    IDictionary<String^, ILinkableTransformation^>^ get ();
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract LinkableTransformationDictionary : IDictionary<string, ILinkableTransformation> with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [IDictionary](https://docs.microsoft.com/dotnet/api/system.collections.generic.idictionary-2){target="_blank"}[]{#LST30E5BD9A_1}

[String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"},
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)[]{#LST30E5BD9A_2}
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
In order for a transformation to be added to the ordered
[TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm)
it must first be created within the
[LinkableTransformationDictionary]{.selflink}. However, transformations
may be stored in the dictionary without participating in the chained
transformation.

Transformations are added to the dictionary by using the
[CreateLinkableTransformation(String,
CSTransformLinkConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_CreateLinkableTransformation.htm)
method of this
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface. They may be removed from the dictionary by using the
dictionary\'s
[Remove(T)](https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1.remove#system-collections-generic-icollection-1-remove(-0)){target="_blank"}
method.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IAltCoordSystemPath
Interface](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IAltCoordSystemPath[]{#LST30E5BD9A_3}](M_Intergraph_CoordSystems_IAltCoordSystemPath_CreateLinkableTransformation.htm)

CreateLinkableTransformation(String, CSTransformLinkConstants)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
