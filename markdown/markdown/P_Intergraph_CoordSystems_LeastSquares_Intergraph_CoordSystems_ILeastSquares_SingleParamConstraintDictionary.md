::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LST8F33E8A5_0}
  ILeastSquares[]{#LST8F33E8A5_1}
  SingleParamConstraintDictionary Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the dictionary of single parameter constraints. Each dictionary
entry specifies a constraint upon a particular parameter of the
calculated transformation (a particular element of the
[TransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_TransformationParameters.htm)
array).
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
IDictionary<int, double> ILeastSquares.SingleParamConstraintDictionary { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private ReadOnly Property SingleParamConstraintDictionary As IDictionary(Of Integer, Double)
    Implements ILeastSquares.SingleParamConstraintDictionary
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property IDictionary<int, double>^ SingleParamConstraintDictionary {
    IDictionary<int, double>^ get () sealed = ILeastSquares::SingleParamConstraintDictionary::get;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract SingleParamConstraintDictionary : IDictionary<int, float> with get
private override SingleParamConstraintDictionary : IDictionary<int, float> with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [IDictionary](https://docs.microsoft.com/dotnet/api/system.collections.generic.idictionary-2){target="_blank"}[]{#LST8F33E8A5_2}

[Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"},
[Double](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}[]{#LST8F33E8A5_3}

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LST8F33E8A5_4}](P_Intergraph_CoordSystems_ILeastSquares_SingleParamConstraintDictionary.htm)

SingleParamConstraintDictionary\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Each dictionary entry consists of a unique key and a corresponding
value. The key for a **SingleParamConstraintDictionary** entry is a
unique index value identifying an element in the
[TransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_TransformationParameters.htm)
array. The corresponding value is the value to which that parameter is
constrained.

Entries are added to the dictionary using its [Add(TKey,
TValue)](https://docs.microsoft.com/dotnet/api/system.collections.generic.idictionary-2.add#system-collections-generic-idictionary-2-add(-0-1)){target="_blank"}
method. They may be removed using its
[Remove(TKey)](https://docs.microsoft.com/dotnet/api/system.collections.generic.idictionary-2.remove#system-collections-generic-idictionary-2-remove(-0)){target="_blank"}
method.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
:::::
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
