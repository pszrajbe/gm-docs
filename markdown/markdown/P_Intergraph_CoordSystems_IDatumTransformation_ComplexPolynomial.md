::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IDatumTransformation[]{#LST6033DDF7_0}
  ComplexPolynomial Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the
[IComplexPolynomial](T_Intergraph_CoordSystems_IComplexPolynomial.htm)
interface used by the given
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface to define parameters specific to the Complex Polynomial
geodetic datum transformation model. This property is valid only if the
[ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm)
property has the value [csdtComplexPolynomial]{.code}.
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
IComplexPolynomial ComplexPolynomial { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
ReadOnly Property ComplexPolynomial As IComplexPolynomial
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property IComplexPolynomial^ ComplexPolynomial {
    IComplexPolynomial^ get ();
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ComplexPolynomial : IComplexPolynomial with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [IComplexPolynomial](T_Intergraph_CoordSystems_IComplexPolynomial.htm)
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IDatumTransformation
Interface](T_Intergraph_CoordSystems_IDatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IComplexPolynomial[]{#LST6033DDF7_1}](P_Intergraph_CoordSystems_IComplexPolynomial_ComplexPolyModelTypeStrings.htm)

ComplexPolyModelTypeStrings
:::

::: seeAlsoStyle
[IComplexPolynomial[]{#LST6033DDF7_2}](P_Intergraph_CoordSystems_IComplexPolynomial_ModelTypeString.htm)

ModelTypeString
:::

::: seeAlsoStyle
[IComplexPolynomial[]{#LST6033DDF7_3}](P_Intergraph_CoordSystems_IComplexPolynomial_ModelTypeValue.htm)

ModelTypeValue
:::
::::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
