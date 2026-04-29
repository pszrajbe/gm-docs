## Animate Style Dialog Box {#t131003 .heading2}

The **Animate Style** dialog box, which is opened from the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box, allows you to set the
animation properties of the root style.  For more information, see the
[Animating Styles](animating_styles.htm "Animating Styles"){#h131004
.jumptemplate target="_self"} topic.

### Dialog Box Options {#dialog-box-options .heading3}

**Animate**

Click to place a check in this box, which indicates whether the
animation is enabled.  When checked, the remaining dialog box options
are enabled to allow you to specify when the animation will start.  This
option is unchecked by default.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} All animated content is drawn on
top of all other map content. An animated item\'s order on the legend
will not influence how it is displayed with other non-animated legend
items; however, it will influence how it is ordered between other
animated legend items.

**Upon display**

Select this option to set the start time as being the first time the
style is used to display data.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Once animation is started, the
date/time for the **Upon display** selection is calculated, and, in
subsequent recalls of the **Animate Style** dialog box, the **At
specified time** option is shown as being selected instead of **Upon
display**.  The date/time of the **Upon display** option will be
displayed in the **Date/Time** text box.

**At specified time**

Select this option to specify a date/time for animation to start.  When
this option is selected, you may type the date and time (in accordance
with the local settings) in the text box below the **At specified time**
option.  The default value is the current system time when the option is
selected.

**Date/Time**

When the **At specified time** option is selected, this button is
enabled to allow you to pick the date for the start time of the
animation from the
**[Date/Time](date_time_dialog_box.htm "Date/Time Dialog Box"){#h131035
.jumptemplate target="_self"}** dialog box.

**Expression**

Click to open the **[Functional
Attribute](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008
.jumptemplate target="_self"}** dialog box and to enter an expression
for the start time of the animation.  This button is enabled only when
the **At specified time** option is selected.  The expression must
evaluate to a Date type value and will replace the contents of the **At
specified time** text box.
