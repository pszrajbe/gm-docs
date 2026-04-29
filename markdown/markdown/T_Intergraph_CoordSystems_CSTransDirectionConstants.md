::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSTransDirectionConstants Enumeration                               |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSTransDirectionConstants** enumeration is used with the
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface\'s [AddChainLink(ILinkableTransformation, Boolean,
CSTransDirectionConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_AddChainLink.htm)
method as the list of options available for specifying the
transformation direction which the
[AddChainLink(ILinkableTransformation, Boolean,
CSTransDirectionConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_AddChainLink.htm)
method should use in determining its ability to strengthen the
transformation chain, when the option to strengthen has been specified.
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
public enum CSTransDirectionConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSTransDirectionConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSTransDirectionConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSTransDirectionConstants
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
      Member name                Value   Description
  --- -------------------------- ------- -------------
      [cstdForward]{.selflink}   0       Forward
      [cstdInverse]{.selflink}   1       Inverse
      [cstdIgnored]{.selflink}   2       Ignored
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
Currently the only strengthening performed by the
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface\'s [AddChainLink(ILinkableTransformation, Boolean,
CSTransDirectionConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_AddChainLink.htm)
method is the addition of one or more datum transformation links between
two coordinate system links. Because all such datum transformations
currently available are bi-directional and transformation between two
coordinate systems is also bi-directional, there is typically no
difference between specifying the forward or inverse direction with the
[AddChainLink(ILinkableTransformation, Boolean,
CSTransDirectionConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_AddChainLink.htm)
method. Users should specify [cstdForward]{.code} for the required
parameter.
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
