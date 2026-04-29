::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IStandardMolodensky[]{#LSTF36BE5C4_0}
  ForwardInputSpaceEllipsoidValue Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the Standard Molodensky transformation\'s forward input
space reference ellipsoid using a predefined ellipsoid constant.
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
CSEllipsoidConstants ForwardInputSpaceEllipsoidValue { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property ForwardInputSpaceEllipsoidValue As CSEllipsoidConstants
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property CSEllipsoidConstants ForwardInputSpaceEllipsoidValue {
    CSEllipsoidConstants get ();
    void set (CSEllipsoidConstants value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ForwardInputSpaceEllipsoidValue : CSEllipsoidConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSEllipsoidConstants](T_Intergraph_CoordSystems_CSEllipsoidConstants.htm)
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The **ForwardInputSpaceEllipsoidValue** property will be set
automatically when the datum transformation\'s forward input space
geodetic datum is set, provided that datum is not explicitly undefined
or user-defined. Because named horizontal datums have this ability to
automatically set Standard Molodensky ellipsoid information, named
datums are preferable to the user-defined datum setting.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IStandardMolodensky
Interface](T_Intergraph_CoordSystems_IStandardMolodensky.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTF36BE5C4_1}](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEccentricity.htm)

ForwardInputSpaceEccentricity
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTF36BE5C4_2}](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEllipsoidString.htm)

ForwardInputSpaceEllipsoidString
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTF36BE5C4_3}](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEquatorialRadius.htm)

ForwardInputSpaceEquatorialRadius
:::
::::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
