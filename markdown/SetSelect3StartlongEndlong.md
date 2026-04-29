# SetSelect Method

::: {align="left"}
  --
  --
:::

Description

The SetSelect method assigns the beginning and ending values of a
specific range of text to select.

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert
index.  Regardless of the range defined with the SetSelect method, the
following methods and properties affect the entire TextBox object
definition:

                   Properties                      Methods

            \~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~

                   IsEmpty                       Clear

The default setting of this range is Start = 0, End = 0.  To change all
of the text in the TextBox object, set the parameters = 0, 0,
igTextSelectAll.  When using igTextSelectAll to select all of the text,
it is not necessary to define the Start and End indexes.

If a paragraph style is specified when using the SetSelect method of the
TextEdit object, the definition applies to only specific paragraphs that
contain part of the range.  If the range is defined Start = 0, End = 0,
the first paragraph is changed.  

The following methods and properties of the TextEdit object pertain to
this paragraph style definition:

                   Properties                       Methods

            \~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~

                   AfterSpacing              GetLineLeading

                   AspectRatio               SetLineLeading

                   BeforeSpacing

                   FirstLineIndent

                   LeftIndent

                   ParagraphAlignment

                   RightIndent

When using the SetSelect method, the following methods and properties of
the TextEdit object can be used to define a character style:

                   Properties                        Methods

            \~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~

                   Bold                              GetSelect

                   Characters                     GetTextSizeAndMethod

                  
Color                             SetTextSizeAndMethod

                   Font                              GetTextSize

                   InsertIndex                    SetTextSize

                   Italic                              

                   Language                       

                   LineSpacing                   

                   TextSize                        

                   Underline

Syntax

[object]{.variable}.[SetSelect*(Start, End, Option)*]{.label}

  ----------- --------------------- ---------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type             Description
  Start       long                  Required. This parameter defines the beginning of the range to select the specified text.
  End         long                  Required. This parameter defines the ending of the range to select the specified text.
  Option      TextSelectConstants   Required. This parameter defines the value of text selection such as selecting all, paragraph, a range, or a single word.
  ----------- --------------------- ---------------------------------------------------------------------------------------------------------------------------
