::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IAltCoordSystemPath[]{#LST15AA3877_0}
  CreateLinkableTransformation Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Creates a transformation of a specified type, adds its
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface to the
[LinkableTransformationDictionary](P_Intergraph_CoordSystems_IAltCoordSystemPath_LinkableTransformationDictionary.htm),
and returns its
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface to the caller.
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
ILinkableTransformation CreateLinkableTransformation(
    string name,
    CSTransformLinkConstants type
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Function CreateLinkableTransformation ( 
    name As String,
    type As CSTransformLinkConstants
) As ILinkableTransformation
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
ILinkableTransformation^ CreateLinkableTransformation(
    String^ name, 
    CSTransformLinkConstants type
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract CreateLinkableTransformation : 
        name : string * 
        type : CSTransformLinkConstants -> ILinkableTransformation 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[name]{.parameter}
:   Type: [System[]{#LST15AA3877_1}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    Name for transformation being created. This name identifies the
    transformation within the
    [LinkableTransformationDictionary](P_Intergraph_CoordSystems_IAltCoordSystemPath_LinkableTransformationDictionary.htm).

[type]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST15AA3877_2}](T_Intergraph_CoordSystems_CSTransformLinkConstants.htm)
    CSTransformLinkConstants\
    Type of transformation being created.

#### Return Value {#return-value .subHeading}

Type: [ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)\
The
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface for the transformation that has been created and added to the
[LinkableTransformationDictionary](P_Intergraph_CoordSystems_IAltCoordSystemPath_LinkableTransformationDictionary.htm).
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The type of the transformation is specified using a predefined type
constant. The transformation can be one of four types: coordinate
system, datum transformation, least squares transformation, or reference
space manager.

Because a reference space manager transformation usually exists
contained within an overall coordinate system transformation, the
[cstlReferenceSpaceMgr]{.code} type transformation is not typically
specified as the type parameter.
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
[IAltCoordSystemPath[]{#LST15AA3877_3}](P_Intergraph_CoordSystems_IAltCoordSystemPath_LinkableTransformationDictionary.htm)

LinkableTransformationDictionary
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
