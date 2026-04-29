::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IDatumTransformation[]{#LST2A1145F8_0}
  BursaWolf Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the [IBursaWolf](T_Intergraph_CoordSystems_IBursaWolf.htm)
interface used by the given
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface to define parameters specific to the Bursa-Wolf geodetic datum
transformation model. This property is valid only if the
[ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm)
property has the value [csdtBursaWolf]{.code}.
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
IBursaWolf BursaWolf { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
ReadOnly Property BursaWolf As IBursaWolf
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property IBursaWolf^ BursaWolf {
    IBursaWolf^ get ();
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract BursaWolf : IBursaWolf with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [IBursaWolf](T_Intergraph_CoordSystems_IBursaWolf.htm)
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IDatumTransformation
Interface](T_Intergraph_CoordSystems_IDatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IBursaWolf[]{#LST2A1145F8_1}](P_Intergraph_CoordSystems_IBursaWolf_DeltaScale.htm)

DeltaScale
:::

::: seeAlsoStyle
[IBursaWolf[]{#LST2A1145F8_2}](P_Intergraph_CoordSystems_IBursaWolf_DeltaX.htm)

DeltaX
:::

::: seeAlsoStyle
[IBursaWolf[]{#LST2A1145F8_3}](P_Intergraph_CoordSystems_IBursaWolf_DeltaY.htm)

DeltaY
:::

::: seeAlsoStyle
[IBursaWolf[]{#LST2A1145F8_4}](P_Intergraph_CoordSystems_IBursaWolf_DeltaZ.htm)

DeltaZ
:::

::: seeAlsoStyle
[IBursaWolf[]{#LST2A1145F8_5}](P_Intergraph_CoordSystems_IBursaWolf_OmegaX.htm)

OmegaX
:::

::: seeAlsoStyle
[IBursaWolf[]{#LST2A1145F8_6}](P_Intergraph_CoordSystems_IBursaWolf_OmegaY.htm)

OmegaY
:::

::: seeAlsoStyle
[IBursaWolf[]{#LST2A1145F8_7}](P_Intergraph_CoordSystems_IBursaWolf_OmegaZ.htm)

OmegaZ
:::
::::::::::::
::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
