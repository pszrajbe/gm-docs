::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  DatumTransformation[]{#LSTD5882C14_0}
  MolodenskyBadekas Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the
[MolodenskyBadekas](T_Intergraph_CoordSystems_MolodenskyBadekas.htm)
object used by the given
[DatumTransformation](T_Intergraph_CoordSystems_DatumTransformation.htm)
object to define parameters specific to the Molodensky-Badekas geodetic
datum transformation model. This property is valid only if the
[ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm)
property has the value [csdtMolodenskyBadekas]{.code}.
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
public MolodenskyBadekas MolodenskyBadekas { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public ReadOnly Property MolodenskyBadekas As MolodenskyBadekas
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public:
property MolodenskyBadekas^ MolodenskyBadekas {
    MolodenskyBadekas^ get ();
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
member MolodenskyBadekas : MolodenskyBadekas with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [MolodenskyBadekas](T_Intergraph_CoordSystems_MolodenskyBadekas.htm)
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
[DatumTransformation
Class](T_Intergraph_CoordSystems_DatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[MolodenskyBadekas[]{#LSTD5882C14_1}](P_Intergraph_CoordSystems_MolodenskyBadekas_DeltaScale.htm)

DeltaScale
:::

::: seeAlsoStyle
[MolodenskyBadekas[]{#LSTD5882C14_2}](P_Intergraph_CoordSystems_MolodenskyBadekas_DeltaX.htm)

DeltaX
:::

::: seeAlsoStyle
[MolodenskyBadekas[]{#LSTD5882C14_3}](P_Intergraph_CoordSystems_MolodenskyBadekas_DeltaY.htm)

DeltaY
:::

::: seeAlsoStyle
[MolodenskyBadekas[]{#LSTD5882C14_4}](P_Intergraph_CoordSystems_MolodenskyBadekas_DeltaZ.htm)

DeltaZ
:::

::: seeAlsoStyle
[MolodenskyBadekas[]{#LSTD5882C14_5}](P_Intergraph_CoordSystems_MolodenskyBadekas_OmegaX.htm)

OmegaX
:::

::: seeAlsoStyle
[MolodenskyBadekas[]{#LSTD5882C14_6}](P_Intergraph_CoordSystems_MolodenskyBadekas_OmegaY.htm)

OmegaY
:::

::: seeAlsoStyle
[MolodenskyBadekas[]{#LSTD5882C14_7}](P_Intergraph_CoordSystems_MolodenskyBadekas_OmegaZ.htm)

OmegaZ
:::

::: seeAlsoStyle
[MolodenskyBadekas[]{#LSTD5882C14_8}](P_Intergraph_CoordSystems_MolodenskyBadekas_RotationOriginX.htm)

RotationOriginX
:::

::: seeAlsoStyle
[MolodenskyBadekas[]{#LSTD5882C14_9}](P_Intergraph_CoordSystems_MolodenskyBadekas_RotationOriginY.htm)

RotationOriginY
:::

::: seeAlsoStyle
[MolodenskyBadekas[]{#LSTD5882C14_10}](P_Intergraph_CoordSystems_MolodenskyBadekas_RotationOriginZ.htm)

RotationOriginZ
:::
:::::::::::::::
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
