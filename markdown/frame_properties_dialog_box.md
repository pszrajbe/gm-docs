## Frame Properties Dialog Box {#t131034 .heading2}

The **Frame Properties** dialog box allows you to define the properties
for a specific animation frame. The available options on the dialog box
change according to the selected style property.

### Dialog Box Options {#dialog-box-options .heading3}

**Name**

Modify the frame name by typing another name in this text box.  The
frame name must be unique among the frame collection.

**Transition**

In this group you can define the transition type and the transition
interval.

**Type**

Select a transition type from the drop-down list.  This defines the
transition of a value from one to another, and there are three options:

- **Standard** --- Display the animation property value for the life of
  the transition interval.  **Standard** is the default value.  If the
  selected property does not support ramping, the drop-down list is set
  to its default value and is disabled.
- **Ramp Value** --- Ramp the value of the current item to the value of
  the next item over the specified transition interval.  The number of
  ramps is determined by the total transition interval divided by an
  internal ramp time interval.  This selection is available when the
  style property to animate is not a color type property.
- **Ramp Color** --- Ramp the value of the current item to the value of
  the next item over the specified transition interval. The number of
  ramps is determined by the total transition interval divided by an
  internal ramp time interval. Color is unique and, as such, needs to be
  noted separately. This selection appears when the style property to
  animate is a color type property.

**Interval**

Specify the length of time to display the animation frame by typing a
value in the text box.  The unit for the time interval is in
milliseconds.  The minimum value is 50, and the maximum value is the
maximum integer value.  Any value outside the range will display an
error message indicating that the value is out of range.  The default
value is 1000 milliseconds (or 1 second).

**Property**

In this group you can specify a value or an expression for the property.
 The title of this frame changes to the name of the style property to be
animated.

**Value**

Select a constant value for the animation property.  The appearance of
this option varies according to the nature of the style property to be
animated.  It may be a sequence type (solid, dotted, and so forth),
color, boolean (true/false), angle, distance, size, width, or style.
 The value must always be defined.  The default value is the current
value of the style property.

**Expression**

Click this button to edit the expression with the **[Functional
Attribute](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008
.jumptemplate target="_self"}** dialog box.  The expression built by the
**Functional Attribute** dialog box will replace the contents of the
**Expression** text box.  You can also type the expression directly into
the **Expression** text box below the **Expression** button.  If an
expression is given, it will be used in place of the value for the
animation property.  The default value of the text box is that it is
empty.
