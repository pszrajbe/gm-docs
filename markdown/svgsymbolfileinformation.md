### SVG Symbol File Information {#t121576 .heading3}

Scalable Vector Graphics (SVG) is an industry standard that is used by
GeoMedia for rendering a symbol. The file type can contain a single
symbol representation or contain multiple symbol definitions in the form
of a library.

A library file type may contain embedded text elements within the symbol
that can be tied to attributes/expressions. This provides a parametric
symbol capability in which the symbol text changes based on the
attribute/expression value for each feature instance, for example,
Interstate Highway Shields require a unique highway number. Support is
provided for a single text element within each symbol. If a text element
exists in the chosen symbol, an attribute/expression may be chosen for
association with the text element. As the symbol is drawn for a feature,
the designated text within the symbol is substituted with the value of
the designated attribute/expression for that feature.

An SVG document is created according to the standard W3C SVG
specifications, which allows support for certain attributes and elements
to facilitate parametric behavior. The following are the major sections
of an SVG document relevant to symbol usage.

- **XML version and encoding** - a standard XML header. This header is
  not required. Whether the header is provided or not, UTF-8 encoding is
  always assumed.
- **Reference namespaces** - identify namespaces in use within the
  document. If GeoMedia-structured symbol parameters are to be used, the
  gmsvgsym namespace must be referenced.
- **svg** - this root element for the document holds the sections for
  metadata (metadata), graphics definitions (symbol), and drawing
  objects (use).
- **metadata** - may include the GeoMedia SVG Symbol Metadata extension.
- **symbol** - contains symbols definitions for a multi-symbol file.
  This section is used to segregate symbol definitions from actual
  drawing requests.
- **use** - specifies actual use of a symbol definition at a particular
  coordinate location, for visualization within an SVG viewer. This
  element is not required by GeoMedia's SVG interpreter, but is required
  by SVG viewers.

SVG files can represent a single symbol by interpreting the entire file
as a symbol or as a library of symbols. If it takes the form of a
library, then each symbol section contains the actual symbol
definitions. Symbols may be composed of various SVG geometry elements,
styling, clipping, transformations, etc. The sections below describe the
supported SVG elements for the GeoMedia SVG symbol renderer, but in some
cases not all characteristics of these elements are supported. If a
symbol contains unsupported elements or elements of the symbol contain
unsupported characteristics, the symbol may not be supported or the
characteristics may be ignored.

All distance and coordinate values, including those of fonts, are given
in the units supported in the SVG specification (e.g. 1mm, 1cm, 1px,
1pt, 1em, 1ex, etc.). Since the XML is structured as UTF-8, the GeoMedia
SVG symbol renderer also handles Unicode symbols.

SVG files in SVG 1.1 format are supported.  See the W3C SVG
specifications for further details on each element.

##  {#section .heading2}

## Supported SVG Elements {#supported-svg-elements .heading2}

General Elements

svg

The \<svg\> element is a document fragment for the SVG-structured
contents to follow. The attributes of the SVG element that are supported
are as follows:

  ---------------- --------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Attribute        Value                                   Description
  xmlns            \"http://www.w3.org/2000/svg\"          Defines the default namespace of the XML document.
  xmlns:xlink      \"http://www.w3.org/1999/xlink\"        Defines the xlink namespace and sets it to the xlink prefix. It is only required if someone uses the namespace.
  xmlns:svg        \"http://www.w3.org/2000/svg\"          Defines the namespace for SVG elements. Not required if SVG namespace is the default.
  xmlns:gmsvgsym   \"\"                                    Used to defined SVG metadata that is specific to GeoMedia's use. This is not required if parametric behavior is not required by the symbol.
  viewBox          X origin, y origin, width and height.   This defines the bounding box of the view port and is in the default units. The user cannot specify units for any of the 4 properties. The viewBox attribute is required.
  ---------------- --------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------

symbol

The \<symbol\> element is used to logically collect elements together to
form a symbol. It is much like a \<g\> element with the exception that a
symbol does not render. To utilize a symbol element within an SVG
viewer, it should be referenced by a use element. The symbol defines its
size using the viewBox attribute. Multiple symbols can exist within an
SVG document to provide a symbol library.

  ----------- --------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Attribute   Value                                   Description
  viewBox     X origin, y origin, width and height.   This defines the bounding box of the view port and is in the default units. The user cannot specify units for any of the 4 properties. The viewBox attribute is required.
  id          String                                  The identifier for the element. Although not required by SVG, the GeoMedia SVG symbol renderer requires it to exist.
  ----------- --------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------

use

The \<use\> element is used to define which symbols to actually use from
a multi-symbol file. The user specifies a URI in an xlink:href attribute
and specifies the x and y location where the items (0,0) point should be
moved to. This component is not used by the GeoMedia SVG symbol
renderer, and if included as a part of the symbol definition, it is
ignored. The \<use\> element is also used to place a referenced element
at a new location. This element could be a symbol or any other named
element.

g

The \<g\> element gathers all its child elements as a group and has an
id attribute to give that group a unique name.

+-----------+-----+--------+-------------------------------------------+
|           |     |        |                                           |
+-----------+-----+--------+-------------------------------------------+
| Attribute | Value        | Description                               |
+-----------+-----+--------+-------------------------------------------+
| id              | String | The identifier for the element. Not       |
|                 |        | required.                                 |
+-----------------+--------+-------------------------------------------+

metadata

Metadata included in the SVG content is specified within the
\<metadata\> element and allows symbol creators to define their own
metadata for the symbol file. GeoMedia has introduced the following new
namespace to address parametric behavior:

xmlns:gmsvgsym=\"http://www.intergraph.com/GeoMedia/svgsym\"

The XML schema for this namespace defines a root element
symbolParameters which may contain zero or more individual symbol
parameters for influencing the symbol content of symbols in an SVG
symbol library file.

Shared Attribute

Attributes such as style, class, transforms, fill, stroke, clipping,
etc. can appear at various levels in the hierarchy and they are
inherited when rendering the underlying elements such as: line, rect,
circle, polyline, polygon, path, etc.

Geometry Elements

line

The 'line' element is fully supported; however, some attributes may be
ignored. Reference the SVG specification for further details.

polyline and polygon

The 'polyline' and 'polygon' elements are fully supported; however, some
attributes may be ignored. Reference the SVG specification for further
details.

rect

The 'rect' element is fully supported; however, some attributes may be
ignored. Reference the SVG specification for further details.

circle

The 'circle' element is fully supported; however, some attributes may be
ignored. Reference the SVG specification for further details.

ellipse

The 'ellipse' element is fully supported; however, some attributes may
be ignored. Reference the SVG specification for further details.

path

The 'path' element is fully supported; however, some attributes may be
ignored. Reference the SVG specification for further details.

text

The following section defines attributes of a text element. These are
the only attributes supported and all other attributes are ignored.

+-------------+------------------+------------------+------------------+
|             |                  |                  |                  |
+-------------+------------------+------------------+------------------+
| Attribute   | Value            | Description                         |
+-------------+------------------+------------------+------------------+
| x           | x-upper-left                        | The horizontal   |
|             |                                     | coordinate of    |
|             |                                     | the upper-left   |
|             |                                     | point of the     |
|             |                                     | text. No units   |
|             |                                     | can be given     |
|             |                                     | with the value.  |
+-------------+-------------------------------------+------------------+
| y           | y-upper-left                        | The vertical     |
|             |                                     | coordinate of    |
|             |                                     | the upper-left   |
|             |                                     | point of the     |
|             |                                     | text. No units   |
|             |                                     | can be given     |
|             |                                     | with the value.  |
+-------------+-------------------------------------+------------------+
| text-anchor | \"start\", \"middle\", or \"end\"   | The text-anchor  |
|             |                                     | attribute        |
|             |                                     | controls the     |
|             |                                     | horizontal       |
|             |                                     | location of the  |
|             |                                     | anchor point.    |
|             |                                     | This is a left,  |
|             |                                     | center or right  |
|             |                                     | alignment for    |
|             |                                     | the text at the  |
|             |                                     | x and y origin.  |
+-------------+-------------------------------------+------------------+
| id          | String                              | The identifier   |
|             |                                     | for the element. |
|             |                                     | Not required.    |
+-------------+-------------------------------------+------------------+

Styling

Although there are limits to the styling supported, the GeoMedia SVG
symbol renderer supports rich styling capabilities. Styling using CSS is
limited. Reference the SVG Specification for details about styling.
Style inheritance rules are enforced.

Painting

In the area of painting elements, the GeoMedia SVG symbol renderer
supports most characteristics for simple fill and stroking. One
limitation is that the fill-rule is not fully supported with
self-intersecting geometry elements. Another limitation exists in
support for miter limits in stroking.

For gradient or pattern fills, there is no support; however, gradient
fill definitions are parsed to determine a reasonable color to display
to ensure that something is drawn close to the expected color.

Marker properties are not supported.

Inheritance of painting properties is fully supported.

Fonts

Fonts are supported by the GeoMedia SVG Symol Server with limitations on
some of the properties.

Transformations

Coordinates are assumed to be defined in pixel space and transformations
are built based on this pixel space. Transforms can be put at different
levels of the system and are cumulative based on the view box.

Clipping

Clipping is supported by the GeoMedia SVG symbol renderer.

SVG Symbol Example

``` preformatted
<?xml version="1.0" encoding="UTF-8"?>
```

``` preformatted
<svg  xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:gmsvgsym="http://www.intergraph.com/GeoMedia/svgsym>
```

``` preformatted
```

``` preformatted
<metadata>
```

``` preformatted
    <gmsvgsym:symbolParameter gmsvgsym:version="1.0">
```

``` preformatted
         <gmsvgsym:textContent gmsvgsym:styleProp="TextProperty1" gmsvgsym:replaceID="Text_1"/>
```

``` preformatted
    </gmsvgsym:symbolParameter>
```

``` preformatted
</metadata>
```

``` preformatted
```

``` preformatted
<symbol id="Symbol_1" viewBox="0 0 400 388" style="stroke-linejoin:round">
```

``` preformatted
<g id="Group_1" style="stroke-width:1; stroke:#000000; fill:none;">
```

``` preformatted
  <path id="LineString2d_1"  d="M164,199 L141,128 L201,83 L126,83 L103,11 L80,83 L4,83 L66,127 L43,198 L103,155 L164,199 z" />
```

``` preformatted
  <path id="LineString2d_2" d="M139,164 L125,123 L161,96 L117,96 L103,54 L90,96 L45,96 L81,122 L68,164 L103,139 L139,164 z" />
```

``` preformatted
  <circle id ="Circle2d_1" cx="103" cy="115" r="15"/>
```

``` preformatted
  <text id="Text_1" x="91" y="119" style="font-size:10;font-family:Arial;fill:#0000ff;" >
```

``` preformatted
DPW
```

``` preformatted
  </text>
```

``` preformatted
</g>
```

``` preformatted
</symbol>
```

``` preformatted
```

``` preformatted
<use xlink:href="#Symbol_1" x="100" y="100"/>
```

``` preformatted
</svg>
```

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define Symbol File                                   |
| Utility](121565.htm){target="_self"}                                  |
|                                                                       |
| [Defining Symbol Files](defining_symbol_files.htm){target="_self"}    |
|                                                                       |
| [Define Symbol File Dialog                                            |
| Box](define_symbol_file_db.htm){target="_self"}                       |
|                                                                       |
| [Add Symbols Dialog Box](add_symbols_db.htm){target="_self"}          |
|                                                                       |
| [Edit Symbols Dialog Box](edit_symbols_db.htm){target="_self"}        |
|                                                                       |
| [Command Line Syntax](command_line_syntax.htm){target="_self"}        |
|                                                                       |
| [About Hexagon](573725_7.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_6.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
