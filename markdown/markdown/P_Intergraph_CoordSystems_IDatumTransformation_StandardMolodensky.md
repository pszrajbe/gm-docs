::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IDatumTransformation[]{#LSTB0357976_0}
  StandardMolodensky Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the
[IStandardMolodensky](T_Intergraph_CoordSystems_IStandardMolodensky.htm)
interface used by the given
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface to define parameters specific to the Standard Molodensky
geodetic datum transformation model. This property is valid only if the
[ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm)
property has the value [csdtStandardMolodensky]{.code}.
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
IStandardMolodensky StandardMolodensky { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
ReadOnly Property StandardMolodensky As IStandardMolodensky
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property IStandardMolodensky^ StandardMolodensky {
    IStandardMolodensky^ get ();
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract StandardMolodensky : IStandardMolodensky with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [IStandardMolodensky](T_Intergraph_CoordSystems_IStandardMolodensky.htm)
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::::::::::::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IDatumTransformation
Interface](T_Intergraph_CoordSystems_IDatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTB0357976_1}](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaEquatorialRadius.htm)

DeltaEquatorialRadius
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTB0357976_2}](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaFlattening.htm)

DeltaFlattening
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTB0357976_3}](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaX.htm)

DeltaX
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTB0357976_4}](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaY.htm)

DeltaY
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTB0357976_5}](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaZ.htm)

DeltaZ
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTB0357976_6}](P_Intergraph_CoordSystems_IStandardMolodensky_EllipsoidStrings.htm)

EllipsoidStrings
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTB0357976_7}](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEccentricity.htm)

ForwardInputSpaceEccentricity
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTB0357976_8}](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEllipsoidString.htm)

ForwardInputSpaceEllipsoidString
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTB0357976_9}](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEllipsoidValue.htm)

ForwardInputSpaceEllipsoidValue
:::

::: seeAlsoStyle
[IStandardMolodensky[]{#LSTB0357976_10}](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEquatorialRadius.htm)

ForwardInputSpaceEquatorialRadius
:::
:::::::::::::::
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
