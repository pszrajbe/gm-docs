![Collapse
image](../icons/collapse_all.gif "Collapse image"){#collapseImage
style="display:none; height:0; width:0;"}![Expand
Image](../icons/expand_all.gif "Expand Image"){#expandImage
style="display:none; height:0; width:0;"}![](../icons/collapse_all.gif){#collapseAllImage
style="display:none; height:0; width:0;"}![](../icons/expand_all.gif){#expandAllImage
style="display:none; height:0; width:0;"}![](../icons/dropdown.gif){#dropDownImage
style="display:none; height:0; width:0;"}![](../icons/dropdownHover.gif){#dropDownHoverImage
style="display:none; height:0; width:0;"}![Copy
image](../icons/copycode.gif "Copy image"){#copyImage
style="display:none; height:0; width:0;"}![CopyHover
image](../icons/copycodeHighlight.gif "CopyHover image"){#copyHoverImage
style="display:none; height:0; width:0;"}

:::: {#header}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  [![](../icons/collapse_all.gif){#toggleAllImage .toggleAll} Collapse AllExpand All ]{onclick="ExpandCollapseAll(toggleAllImage)" style="cursor:default;" onkeypress="ExpandCollapseAll_CheckKey(toggleAllImage, event)" tabindex="0"}    [![](../icons/dropdown.gif){#devlangsDropdownImage} Code: All Code: Multiple Code: C# Code: Visual Basic Code: Visual C++ ]{#devlangsDropdown .filter tabindex="0"}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {#devlangsMenu}
C#\

Visual Basic\

Visual C++\
:::

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  [Intergraph PropertiesControl API Reference]{#runningHeaderText}
  [PropertiesControl[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}FieldChanged Event]{#nsrTitle}
  [PropertiesControl Class](T_Intergraph_GeoMedia_GMControls_PropertiesControl.htm) [See Also](#seeAlsoToggle){onclick="OpenSection(seeAlsoToggle)"} [[Send Feedback](#){onclick="javascript:SubmitFeedback('','Intergraph PropertiesControl API Reference','','','','%0\\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\\A%0\\d','Customer%20Feedback'); return false;"}]{#headfeedbackarea .feedbackhead}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -----------------------------------------------------------------------
  ![](../icons/gradient.gif){#headerBottomImage style="display: none;"}
  -----------------------------------------------------------------------
::::

:::::::::::::: {#mainSection}
::::::::::: {#mainBody}
::: {#allHistory .saveHistory onsave="saveAll()" onload="loadAll()"}
:::

[]{style="color: DarkGray"}

::: summary
The FieldChanged event is fired when a value is changed in the control.
The container (such as the host form) is responsible for handling the
event.
:::

**Namespace:** [Intergraph.GeoMedia.GMControls](N_Intergraph_GeoMedia_GMControls.htm)\
**Assembly:** [Intergraph.GeoMedia.GMControls]{sdata="assembly"} (in
Intergraph.GeoMedia.GMControls.dll) Version: 1.0.0.0 (15.00.0000.00507)

# [![](../icons/collapse_all.gif){#syntaxToggle .toggle}Syntax]{onclick="ExpandCollapse(syntaxToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(syntaxToggle, event)" tabindex="0"} {#syntax .heading}

:::: {#syntaxSection .section}
::: {#syntaxCodeBlocks .code}
[]{codelanguage="CSharp"}

+---------------------------------------------------------------------------+
| C#                                                                        |
+===========================================================================+
| ``` {xml:space="preserve"}                                                |
| public event PropertiesControl..::..FieldChangedEventHandler FieldChanged |
| ```                                                                       |
+---------------------------------------------------------------------------+

[]{codelanguage="VisualBasicDeclaration"}

+------------------------------------------------------------------------------+
| Visual Basic                                                                 |
+==============================================================================+
| ``` {xml:space="preserve"}                                                   |
| Public Event FieldChanged As PropertiesControl..::..FieldChangedEventHandler |
| ```                                                                          |
+------------------------------------------------------------------------------+

[]{codelanguage="ManagedCPlusPlus"}

+---------------------------------------------------------------------------+
| Visual C++                                                                |
+===========================================================================+
| ``` {xml:space="preserve"}                                                |
| public:                                                                   |
|  event PropertiesControl..::..FieldChangedEventHandler^ FieldChanged {    |
|     void add (PropertiesControl..::..FieldChangedEventHandler^ value);    |
|     void remove (PropertiesControl..::..FieldChangedEventHandler^ value); |
| }                                                                         |
| ```                                                                       |
+---------------------------------------------------------------------------+
:::

#### Value {#value .subHeading}

Type:
[Intergraph.GeoMedia.GMControls[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}PropertiesControl[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}FieldChangedEventHandler](T_Intergraph_GeoMedia_GMControls_PropertiesControl_FieldChangedEventHandler.htm)
::::

# [![](../icons/collapse_all.gif){#seeAlsoToggle .toggle}See Also]{onclick="ExpandCollapse(seeAlsoToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(seeAlsoToggle, event)" tabindex="0"} {#see-also .heading}

:::::: {#seeAlsoSection .section}
::: seeAlsoStyle
[PropertiesControl
Class](T_Intergraph_GeoMedia_GMControls_PropertiesControl.htm)
:::

::: seeAlsoStyle
[PropertiesControl[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}PropertiesControl
Members](AllMembers_T_Intergraph_GeoMedia_GMControls_PropertiesControl.htm)
:::

::: seeAlsoStyle
[Intergraph.GeoMedia.GMControls
Namespace](N_Intergraph_GeoMedia_GMControls.htm)
:::
::::::
:::::::::::

:::: {#footer}
::: footerLine
![Footer image](../icons/footer.gif "Footer image"){width="100%"
height="3px"}
:::

[]{#feedback}[]{#fb .feedbackcss} Intergraph PropertiesControl API
Reference

Copyright © 2014 Intergraph Corporation. All Rights Reserved.
::::
::::::::::::::
