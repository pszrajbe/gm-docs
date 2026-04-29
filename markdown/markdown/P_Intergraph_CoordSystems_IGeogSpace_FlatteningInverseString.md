::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IGeogSpace[]{#LST48430FFB_0}
  FlatteningInverseString Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the flattening inverse of the reference ellipsoid using
a formatted string. The flattening inverse of the reference ellipsoid is
a unitless parameter.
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
string FlatteningInverseString { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property FlatteningInverseString As String
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property String^ FlatteningInverseString {
    String^ get ();
    void set (String^ value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract FlatteningInverseString : string with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
This property can be set only if the ellipsoid is set to user-defined.
The ellipsoid can be set to user-defined by setting the
[EllipsoidValue](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidValue.htm)
property to [cseUserDefined]{.code} or by setting the
[EllipsoidString](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidString.htm)
property to \"user-defined (non-standard)\".

The string assigned to the **FlatteningInverseString** property must be
a numeric string greater than 1.0. Setting this property to less than or
equal to 1.0 or including one or more non-numeric characters produces an
error.

In the special case of an ellipsoid that is a sphere, eccentricity and
flattening are both zero and the flattening inverse parameter value
becomes infinite. In that case, this property will return the
(localized) string \"infinite - sphere\". Code that needs to set or
detect this case should use the eccentricity or flattening parameter and
the value zero.

When this property is returned, the string is formatted using the
maximum amount of precision possible for the current flattening inverse
value.

Setting the reference ellipsoid to any value other than user-defined
automatically sets the flattening inverse ellipsoid parameter.

Modifying the flattening inverse parameter value causes a recalculation
of the polar radius, flattening, and eccentricity ellipsoid parameter
values. The equatorial radius is held constant.

Modifying this property after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IGeogSpace Interface](T_Intergraph_CoordSystems_IGeogSpace.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IGeogSpace[]{#LST48430FFB_1}](P_Intergraph_CoordSystems_IGeogSpace_FlatteningInverseValue.htm)

FlatteningInverseValue
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
