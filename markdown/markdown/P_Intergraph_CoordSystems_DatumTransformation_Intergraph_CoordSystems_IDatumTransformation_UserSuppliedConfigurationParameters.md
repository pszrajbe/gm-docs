::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  DatumTransformation[]{#LST15EAABB3_0}
  IDatumTransformation[]{#LST15EAABB3_1}
  UserSuppliedConfigurationParameters Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the user-supplied transformation parameters string. This
string defines the ProgID of the user-supplied object that will be used
to supply the datum transformation functionality, along with any other
parameters that are required to configure the user-supplied object. This
property is valid only if the
[ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm)
property has the value [csdtUserSupplied]{.code}.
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
string IDatumTransformation.UserSuppliedConfigurationParameters { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property UserSuppliedConfigurationParameters As String
    Implements IDatumTransformation.UserSuppliedConfigurationParameters
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property String^ UserSuppliedConfigurationParameters {
    String^ get () sealed = IDatumTransformation::UserSuppliedConfigurationParameters::get;
    void set (String^ value) sealed = IDatumTransformation::UserSuppliedConfigurationParameters::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract UserSuppliedConfigurationParameters : string with get, set
private override UserSuppliedConfigurationParameters : string with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}

#### Implements {#implements .subHeading}

[IDatumTransformation[]{#LST15EAABB3_2}](P_Intergraph_CoordSystems_IDatumTransformation_UserSuppliedConfigurationParameters.htm)

UserSuppliedConfigurationParameters\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The string assigned to this property must be an alpha-numeric character
string that consists of a semicolon-delimited sequence of name-value
pairs in the form of \"name=value;\". The first such name-value pair is
required to have the name \"ProgID,\" and its value specifies the ProgID
for a user-supplied object that supplies the user-supplied datum
transformation and has properties and methods conforming to the
**IGMUserSuppliedTransformation** COM interface specification.

When this property is set, if the value of the property changes, the
ProgID will be extracted from the string and used to create the desired
user-supplied transformation object. Any such previously existing object
will be released. Internal unmanaged code will obtain an
**IGMUserSuppliedTransformation** COM interface pointer, and all content
of this **UserSuppliedConfigurationParameters** string that follows the
ProgID definition will be used to set the **ConfigurationParameters**
property on the object\'s **IGMUserSuppliedTransformation** COM
interface. Lastly, this datum transformation\'s internal transformation
graph will be updated based upon the capabilities of the user-supplied
object, as discovered using its
**IGMUserSuppliedTransformation::IsTransformationValid** COM method.

The **IGMUserSuppliedTransformation** COM interface is defined in the
type library *CCSUserSuppliedTransformation.tlb*.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[DatumTransformation
Class](T_Intergraph_CoordSystems_DatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST15EAABB3_3}](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeString.htm)

ModelTypeString
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST15EAABB3_4}](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm)

ModelTypeValue
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
