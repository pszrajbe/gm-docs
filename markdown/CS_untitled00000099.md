# CSTransDirection Constants

### Description

The **CSTransDirectionConstants** enumeration is used with the
**TransLinks.Append** method as the list of options available for
specifying the transformation direction which the **Append** method
should use in determining its ability to strengthen the transformation
chain, when the option to so strengthen has been specified.

### Remarks

Currently the only strengthening performed by the **TransLinks.Append**
method is the addition of one or more datum transformation links between
two coordinate system links. Because all such datum transformations
currently available are bi-directional and transformation between two
coordinate systems is also bi-directional, there is typically no
difference between specifying the forward or inverse direction with the
**TransLinks.Append** method. Internally GeoMedia defaults to using
***cstdForward*** for the required argument.

  ------------------- ----------- -------------
  **Constant**        **Value**   **Meaning**
  ***cstdForward***   0           Forward
  ***cstdInverse***   1           Inverse
  ***cstdIgnored***   2           Ignored
  ------------------- ----------- -------------
