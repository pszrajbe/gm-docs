::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IGeogSpace Interface                                                |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IGeogSpace]{.selflink} interface defines properties for managing
the horizontal geodetic datum and vertical datum used to define the
geographic reference space associated with the
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface.
The [IGeogSpace]{.selflink} interface also defines properties for
managing the reference ellipsoid that is an important component of the
geodetic datum definition.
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
public interface IGeogSpace
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IGeogSpace
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IGeogSpace
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IGeogSpace =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IGeogSpace]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
|                                                       | Name                                                                                        | Description                                                |
+=======================================================+=============================================================================================+============================================================+
| ![Public                                              | [EccentricityString](P_Intergraph_CoordSystems_IGeogSpace_EccentricityString.htm)           | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the eccentricity of the reference          |
|                                                       |                                                                                             | ellipsoid using a formatted string. The eccentricity of    |
|                                                       |                                                                                             | the reference ellipsoid is a unitless parameter.           |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [EccentricityValue](P_Intergraph_CoordSystems_IGeogSpace_EccentricityValue.htm)             | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the eccentricity of the reference          |
|                                                       |                                                                                             | ellipsoid using a double precision value. The eccentricity |
|                                                       |                                                                                             | of the reference ellipsoid is a unitless parameter.        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [EllipsoidString](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidString.htm)                 | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the reference ellipsoid using a character  |
|                                                       |                                                                                             | string from a standard list of ellipsoid character string  |
|                                                       |                                                                                             | names.                                                     |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [EllipsoidStrings](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidStrings.htm)               | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns a collection that enumerates the list of available |
|                                                       |                                                                                             | ellipsoid names.                                           |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [EllipsoidValue](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidValue.htm)                   | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the reference ellipsoid using a predefined |
|                                                       |                                                                                             | ellipsoid constant.                                        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [EquatorialRadius](P_Intergraph_CoordSystems_IGeogSpace_EquatorialRadius.htm)               | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the equatorial radius of the reference     |
|                                                       |                                                                                             | ellipsoid using a double precision value in meters.        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [FlatteningInverseString](P_Intergraph_CoordSystems_IGeogSpace_FlatteningInverseString.htm) | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the flattening inverse of the reference    |
|                                                       |                                                                                             | ellipsoid using a formatted string. The flattening inverse |
|                                                       |                                                                                             | of the reference ellipsoid is a unitless parameter.        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [FlatteningInverseValue](P_Intergraph_CoordSystems_IGeogSpace_FlatteningInverseValue.htm)   | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the flattening inverse of the reference    |
|                                                       |                                                                                             | ellipsoid using a double precision value. The flattening   |
|                                                       |                                                                                             | inverse of the reference ellipsoid is a unitless           |
|                                                       |                                                                                             | parameter.                                                 |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [FlatteningString](P_Intergraph_CoordSystems_IGeogSpace_FlatteningString.htm)               | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the flattening of the reference ellipsoid  |
|                                                       |                                                                                             | using a formatted string. The flattening of the reference  |
|                                                       |                                                                                             | ellipsoid is a unitless parameter.                         |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [FlatteningValue](P_Intergraph_CoordSystems_IGeogSpace_FlatteningValue.htm)                 | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the flattening of the reference ellipsoid  |
|                                                       |                                                                                             | using a double precision value. The flattening of the      |
|                                                       |                                                                                             | reference ellipsoid is a unitless parameter.               |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [GeodeticDatumString](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumString.htm)         | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the horizontal geodetic datum referenced   |
|                                                       |                                                                                             | by all of the reference spaces of the owning               |
|                                                       |                                                                                             | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                             | interface using a character string from a list of standard |
|                                                       |                                                                                             | (predefined) or named (configurable) geodetic datum        |
|                                                       |                                                                                             | character string names.                                    |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [GeodeticDatumStrings](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumStrings.htm)       | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns a collection that enumerates the list of available |
|                                                       |                                                                                             | geodetic datum names.                                      |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [GeodeticDatumValue](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumValue.htm)           | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the horizontal geodetic datum referenced   |
|                                                       |                                                                                             | by all of the reference spaces of the owning               |
|                                                       |                                                                                             | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                             | interface using a constant value from an enumeration.      |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [PolarRadius](P_Intergraph_CoordSystems_IGeogSpace_PolarRadius.htm)                         | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the polar radius of the reference          |
|                                                       |                                                                                             | ellipsoid using a double precision value in meters.        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [VerticalDatumString](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumString.htm)         | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the vertical datum referenced by all of    |
|                                                       |                                                                                             | the reference spaces of the associated                     |
|                                                       |                                                                                             | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                             | interface using a character string from a list of standard |
|                                                       |                                                                                             | (predefined) vertical datum character string names.        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [VerticalDatumStrings](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumStrings.htm)       | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns a collection that enumerates the list of available |
|                                                       |                                                                                             | vertical datum names.                                      |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [VerticalDatumValue](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumValue.htm)           | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the vertical datum referenced by all of    |
|                                                       |                                                                                             | the reference spaces of the associated                     |
|                                                       |                                                                                             | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                             | interface using a constant value from an enumeration.      |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
The horizontal geodetic datum may be defined using a standard
(predefined) or named (configurable) geodetic datum. Vertical datum
definition uses a standard (predefined) list.

The prefered approach for adding a geodetic datum to the system is to
add a named (configurable) datum via the *\\Config\\NamedHDatum.ini*
configuration file. This allows the new entry to be uniquely named and
to be used in the automatic generation of datum transformations, which
is also configurable via the *\\Config\\autodt.ini* file.

It is possible to add a single geodetic datum definition that is not
uniquely named by using the user-defined selection. Setting the geodetic
datum to [csgdUserDefined]{.code} enables selecting and assigning of an
ellipsoid using the [IGeogSpace]{.selflink} interface. Otherwise, the
ellipsoid and its parameters (such as equatorial radius, eccentricity,
etc.) are preset according to the currently assigned geodetic datum.
With the geodetic datum set to [csgdUserDefined]{.code}, setting the
ellipsoid to [cseUserDefined]{.code} enables setting of ellipsoid
parameter values. Ellipsoid parameters are preset according to the
currently-assigned ellipsoid if the geodetic datum is set to
[csgdUserDefined]{.code} but the ellipsoid is not set to
[cseUserDefined]{.code}.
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
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
