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

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  [Intergraph Grid Analysis Platform]{#runningHeaderText}
  [RasterTileStream[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Read Method ]{#nsrTitle}
  [RasterTileStream Class](9d1d1bbd-72a7-1d8b-5142-bf9bd940e242.htm) [See Also](#seeAlsoToggle){onclick="OpenSection(seeAlsoToggle)"} [[Send Feedback](javascript:SubmitFeedback('','Intergraph%20Grid%20Analysis%20Platform','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback');)]{#headfeedbackarea .feedbackhead}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  --
  --
::::

:::::::::::::::: {#mainSection}
::::::::::::: {#mainBody}
::: {#allHistory .saveHistory onsave="saveAll()" onload="loadAll()"}
:::

[]{style="color: DarkGray"}

::: summary
When overridden in a derived class, reads a sequence of bytes from the
current stream and advances the position within the stream by the number
of bytes read.
:::

**Namespace:** [Intergraph.GridAnalysis](74fb9d91-dbbd-f63d-26fd-744afffdae26.htm)\
**Assembly:** [GridAnalysis]{sdata="assembly"} (in GridAnalysis.dll)
Version: 1.0.0.0 (1.0.0.5)

# [![](../icons/collapse_all.gif){#syntaxToggle .toggle}Syntax]{onclick="ExpandCollapse(syntaxToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(syntaxToggle, event)" tabindex="0"} {#syntax .heading}

::::: {#syntaxSection .section style=""}
::: {#syntaxCodeBlocks .code}
[]{codelanguage="CSharp"}

+-----------------------------------------------------------------------+
| C#                                                                    |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| public override int Read(                                             |
|     byte[] buffer,                                                    |
|     int offset,                                                       |
|     int count                                                         |
| )                                                                     |
| ```                                                                   |
+-----------------------------------------------------------------------+

[]{codelanguage="VisualBasicDeclaration"}

+-----------------------------------------------------------------------+
| Visual Basic                                                          |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| Public Overrides Function Read ( _                                    |
|     buffer As Byte(), _                                               |
|     offset As Integer, _                                              |
|     count As Integer _                                                |
| ) As Integer                                                          |
| ```                                                                   |
+-----------------------------------------------------------------------+

[]{codelanguage="ManagedCPlusPlus"}

+-----------------------------------------------------------------------+
| Visual C++                                                            |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| public:                                                               |
| virtual int Read(                                                     |
|     array<unsigned char>^ buffer,                                     |
|     int offset,                                                       |
|     int count                                                         |
| ) override                                                            |
| ```                                                                   |
+-----------------------------------------------------------------------+
:::

::: {#parameters}
#### Parameters {.subHeading}

[buffer]{.parameter}
:   Type:
    [[array\<]{.cpp}]{.languageSpecificText}[System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y){target="_blank"}[[\>]{.cpp}[\[\]]{.cs}[()]{.vb}[\[\]]{.nu}[\[\]]{.fs}]{.languageSpecificText}\
    An array of bytes. When this method returns, the buffer contains the
    specified byte array with the values between [offset]{.parameter}
    and ([offset]{.parameter} + [count]{.parameter} - 1) replaced by the
    bytes read from the current source.

<!-- -->

[offset]{.parameter}
:   Type:
    [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Int32](http://msdn2.microsoft.com/en-us/library/td2s409d){target="_blank"}\
    The zero-based byte offset in [buffer]{.parameter} at which to begin
    storing the data read from the current stream.

<!-- -->

[count]{.parameter}
:   Type:
    [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Int32](http://msdn2.microsoft.com/en-us/library/td2s409d){target="_blank"}\
    The maximum number of bytes to be read from the current stream.
:::

#### Return Value {#return-value .subHeading}

The total number of bytes read into the buffer. This can be less than
the number of bytes requested if that many bytes are not currently
available, or zero (0) if the end of the stream has been reached.
:::::

# [![](../icons/collapse_all.gif){#exceptionsToggle .toggle}Exceptions]{onclick="ExpandCollapse(exceptionsToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(exceptionsToggle, event)" tabindex="0"} {#exceptions .heading}

:::: {#exceptionsSection .section style=""}
::: tableSection
  Exception                                                                                                                                                                    Condition
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
  [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}ArgumentException](http://msdn2.microsoft.com/en-us/library/3w1b3114){target="_blank"}             The sum of [offset]{.parameter} and [count]{.parameter} is larger than the buffer length.
  [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}ArgumentNullException](http://msdn2.microsoft.com/en-us/library/27426hcy){target="_blank"}         [buffer]{.parameter} is null.
  [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}ArgumentOutOfRangeException](http://msdn2.microsoft.com/en-us/library/8xt94y6e){target="_blank"}   [offset]{.parameter} or [count]{.parameter} is negative.
  [System.IO[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}IOException](http://msdn2.microsoft.com/en-us/library/hccy4eyd){target="_blank"}                An I/O error occurs.
  [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}NotSupportedException](http://msdn2.microsoft.com/en-us/library/8a7a4e64){target="_blank"}         The stream does not support reading.
  [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}ObjectDisposedException](http://msdn2.microsoft.com/en-us/library/y31w16ca){target="_blank"}       Methods were called after the stream was closed.
:::
::::

# [![](../icons/collapse_all.gif){#seeAlsoToggle .toggle}See Also]{onclick="ExpandCollapse(seeAlsoToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(seeAlsoToggle, event)" tabindex="0"} {#see-also .heading}

::::: {#seeAlsoSection .section style=""}
::: seeAlsoStyle
[RasterTileStream Class](9d1d1bbd-72a7-1d8b-5142-bf9bd940e242.htm)
:::

::: seeAlsoStyle
[Intergraph.GridAnalysis
Namespace](74fb9d91-dbbd-f63d-26fd-744afffdae26.htm)
:::
:::::
:::::::::::::

:::: {#footer}
::: footerLine
![Footer image](../icons/footer.gif "Footer image"){width="100%"
height="3px"}
:::

[]{#feedback}[]{#fb .feedbackcss}
::::
::::::::::::::::
