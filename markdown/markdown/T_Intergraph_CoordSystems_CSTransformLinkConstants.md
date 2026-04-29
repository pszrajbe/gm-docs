::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSTransformLinkConstants Enumeration                                |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSTransformLinkConstants** enumeration is used with the
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface\'s [CreateLinkableTransformation(String,
CSTransformLinkConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_CreateLinkableTransformation.htm)
method as the list of the types of linkable transformations which may be
created, and with the
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface\'s
[Type](P_Intergraph_CoordSystems_ILinkableTransformation_Type.htm)
read-only property as the list of values used to specify the types of
transformations implemented by a particular usage of the interface.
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
public enum CSTransformLinkConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSTransformLinkConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSTransformLinkConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSTransformLinkConstants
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
      Member name                            Value   Description
  --- -------------------------------------- ------- ---------------------------------------------------------------------------------------------------------------------
      [cstlCoordinateSystem]{.selflink}      0       Transformations defined by an [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) interface.
      [cstlReferenceSpaceMgr]{.selflink}     1       Transformations defined by an [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface.
      [cstlDatumTransformation]{.selflink}   2       Transformations defined by an [IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm) interface.
      [cstlLeastSquares]{.selflink}          3       Transformations defined by an [ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface.
      [cstlAltCoordSystemPath]{.selflink}    4       Transformations defined by an [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm) interface.
:::
:::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
Because the [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm)
interface is always obtained from an
[ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) interface,
the [cstlReferenceSpaceMgr]{.code} value is not normally specified as
the type for the [CreateLinkableTransformation(String,
CSTransformLinkConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_CreateLinkableTransformation.htm)
method when it is invoked.

The current implementation in the Coordinate Systems assembly does not
support nesting of one transformation chain within another. Therefore,
the [cstlAltCoordSystemPath]{.code} value is not valid as input to the
[CreateLinkableTransformation(String,
CSTransformLinkConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_CreateLinkableTransformation.htm)
method.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID4RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

:::: {#ID4RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
