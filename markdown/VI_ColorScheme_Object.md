# ColorScheme Object

### Description

The **ColorScheme** object contains an array of Long values where each
Long value represents a color. Properties for the **ColorScheme** object
define and return the following information about the color scheme:

- Set or return an array of colors (defined as Long values).
- Set or return the name of the color scheme (used for identification
  within the **ColorSchemes** collection).
- Specify the **ColorScheme** object as a random-type or ramp-type color
  scheme.
- Return a pointer to the parent object for the **ColorScheme** object.

The **ColorScheme** object can be one of two types; rotate or ramped. A
rotate-type color scheme consists of an array of colors that are
automatically selected. A ramp-type color scheme consists of an array of
related colors that vary in hue (usually from darker to lighter). For
example, a ramp-type color scheme may consist of Long values for dark
green, medium green, and light green colors. Whereas, a random-type
color scheme may consist of Long values for dark green, light yellow,
and medium red colors.

### Remarks

To add a color scheme to the **ColorSchemes** collection:

1.  Create the **ColorScheme** object with the **CreateObject** or (in
    the context of the GeoMedia application framework) with the
    **Application**.**CreateService** method.
2.  Create an array of Long values for the colors to include in the
    **ColorScheme** object. Assign the array to the **Colors** property
    of **ColorScheme** object.
3.  Set the **Type** and **Name** properties of the **ColorScheme**
    object.
4.  Use the **ColorSchemes**.**Append** method to add the
    **ColorScheme** object to the **ColorSchemes** collection.
