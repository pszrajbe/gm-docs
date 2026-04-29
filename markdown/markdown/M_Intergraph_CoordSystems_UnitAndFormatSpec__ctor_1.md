::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # UnitAndFormatSpec Constructor (UnitAndFormatSpec)                   |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
This constructor requiring an interop object is public in order for
Intergraph assemblies outside of the Coordinate Systems deliverable to
be able to construct a
[UnitAndFormatSpec](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
object within their own API that may be built referencing the Coordinate
Systems interop assembly. Users who need to create a stand-alone
[UnitAndFormatSpec](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
object should use the public default constructor.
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
public UnitAndFormatSpec(
    UnitAndFormatSpec interopUnitFmtSpec
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Sub New ( 
    interopUnitFmtSpec As UnitAndFormatSpec
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public:
UnitAndFormatSpec(
    UnitAndFormatSpec^ interopUnitFmtSpec
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
new : 
        interopUnitFmtSpec : UnitAndFormatSpec -> UnitAndFormatSpec
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[interopUnitFmtSpec]{.parameter}
:   Type: [UnitAndFormatSpec]{.nolink}\
    An **Intergraph.CoordSystems.Interop.UnitAndFormatSpec** object as
    returned from API that references an Intergraph interop assembly.
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[UnitAndFormatSpec
Class](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
:::

::: seeAlsoStyle
[UnitAndFormatSpec
Overload](Overload_Intergraph_CoordSystems_UnitAndFormatSpec__ctor.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::::
::::::::::::::::::::::::
:::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
