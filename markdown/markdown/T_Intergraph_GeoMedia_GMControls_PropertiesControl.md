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

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  [Intergraph PropertiesControl API Reference]{#runningHeaderText}
  [PropertiesControl Class]{#nsrTitle}
  [Members](AllMembers_T_Intergraph_GeoMedia_GMControls_PropertiesControl.htm) [See Also](#seeAlsoToggle){onclick="OpenSection(seeAlsoToggle)"} [[Send Feedback](#){onclick="javascript:SubmitFeedback('','Intergraph PropertiesControl API Reference','','','','%0\\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\\A%0\\d','Customer%20Feedback'); return false;"}]{#headfeedbackarea .feedbackhead}
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -----------------------------------------------------------------------
  ![](../icons/gradient.gif){#headerBottomImage style="display: none;"}
  -----------------------------------------------------------------------
::::

::::::::::::::: {#mainSection}
:::::::::::: {#mainBody}
::: {#allHistory .saveHistory onsave="saveAll()" onload="loadAll()"}
:::

[]{style="color: DarkGray"}

::: summary
The Properties control provides an automated mechanism to review or edit
the properties of a record within a GRecordset. It displays two tabs
that carry general and attribute information, respectively. The control
is used in Select Set Properties command. The Properties control has a
public automation interface that can be used by command writers and
customizers in the application.
:::

**Namespace:** [Intergraph.GeoMedia.GMControls](N_Intergraph_GeoMedia_GMControls.htm)\
**Assembly:** [Intergraph.GeoMedia.GMControls]{sdata="assembly"} (in
Intergraph.GeoMedia.GMControls.dll) Version: 1.0.0.0 (15.00.0000.00507)

# [![](../icons/collapse_all.gif){#syntaxToggle .toggle}Syntax]{onclick="ExpandCollapse(syntaxToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(syntaxToggle, event)" tabindex="0"} {#syntax .heading}

:::: {#syntaxSection .section}
::: {#syntaxCodeBlocks .code}
[]{codelanguage="CSharp"}

+-----------------------------------------------------------------------+
| C#                                                                    |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| public class PropertiesControl : UserControl,                         |
|     IComponentConnector, IStyleConnector                              |
| ```                                                                   |
+-----------------------------------------------------------------------+

[]{codelanguage="VisualBasicDeclaration"}

+-----------------------------------------------------------------------+
| Visual Basic                                                          |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| Public Class PropertiesControl                                        |
|     Inherits UserControl                                              |
|     Implements IComponentConnector, IStyleConnector                   |
| ```                                                                   |
+-----------------------------------------------------------------------+

[]{codelanguage="ManagedCPlusPlus"}

+-----------------------------------------------------------------------+
| Visual C++                                                            |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| public ref class PropertiesControl : public UserControl,              |
|     IComponentConnector, IStyleConnector                              |
| ```                                                                   |
+-----------------------------------------------------------------------+
:::
::::

# [![](../icons/collapse_all.gif){#remarksToggle .toggle}Remarks]{onclick="ExpandCollapse(remarksToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(remarksToggle, event)" tabindex="0"} {#remarks .heading}

::: {#remarksSection .section}
The Properties control is resizable. When it is resized, the control
fits itself to the size of its new container object. The Properties
control requires the Name extension on the GRecordset used with the
control; therefore, any recordset produced with the OpenRecordset method
will not work with the Properties control. If you are using a recordset
produced by CustomDataPipe as input to the Properties control---and if
you want a field in that recordset to be highlighted in red on the
control (a required field)---you must set the GField.Required property
to TRUE on the newly created GField used in the CustomDataPipe.
:::

# [![](../icons/collapse_all.gif){#familyToggle .toggle}Inheritance Hierarchy]{onclick="ExpandCollapse(familyToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(familyToggle, event)" tabindex="0"} {#inheritance-hierarchy .heading}

::: {#familySection .section}
[System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b){target="_blank"}\
  [System.Windows.Threading[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}DispatcherObject](http://msdn2.microsoft.com/en-us/library/ms615925){target="_blank"}\
    [System.Windows[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}DependencyObject](http://msdn2.microsoft.com/en-us/library/ms589309){target="_blank"}\
      [System.Windows.Media[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Visual](http://msdn2.microsoft.com/en-us/library/ms635637){target="_blank"}\
        [System.Windows[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}UIElement](http://msdn2.microsoft.com/en-us/library/ms590078){target="_blank"}\
          [System.Windows[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}FrameworkElement](http://msdn2.microsoft.com/en-us/library/ms602714){target="_blank"}\
            [System.Windows.Controls[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Control](http://msdn2.microsoft.com/en-us/library/ms609826){target="_blank"}\
              [System.Windows.Controls[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}ContentControl](http://msdn2.microsoft.com/en-us/library/ms609797){target="_blank"}\
                [System.Windows.Controls[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}UserControl](http://msdn2.microsoft.com/en-us/library/ms617852){target="_blank"}\
                  [Intergraph.GeoMedia.GMControls[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}PropertiesControl]{.selflink}\
:::

# [![](../icons/collapse_all.gif){#seeAlsoToggle .toggle}See Also]{onclick="ExpandCollapse(seeAlsoToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(seeAlsoToggle, event)" tabindex="0"} {#see-also .heading}

::::: {#seeAlsoSection .section}
::: seeAlsoStyle
[PropertiesControl[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}PropertiesControl
Members](AllMembers_T_Intergraph_GeoMedia_GMControls_PropertiesControl.htm)
:::

::: seeAlsoStyle
[Intergraph.GeoMedia.GMControls
Namespace](N_Intergraph_GeoMedia_GMControls.htm)
:::
:::::
::::::::::::

:::: {#footer}
::: footerLine
![Footer image](../icons/footer.gif "Footer image"){width="100%"
height="3px"}
:::

[]{#feedback}[]{#fb .feedbackcss} Intergraph PropertiesControl API
Reference

Copyright © 2014 Intergraph Corporation. All Rights Reserved.
::::
:::::::::::::::
