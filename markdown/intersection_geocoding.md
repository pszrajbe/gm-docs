### Intersection Geocoding {#t131928 .heading3}

This section discusses intersection address geocoding in centerline
geocoding models.  There are two basic facts about intersection
geocoding:

1.  Intersection geocoding is only possible in centerline geocoding
    models.
2.  Intersection geocoding is done on the fly by intersecting two sets
    of matched street centerlines.  There is no way to pass
    pre-calculated intersection points to the AGI file along with
    centerline data.  However, one could try to create a separate AGI
    file with pre-calculated intersection points based on a rooftop
    geocoding model (but it is not what we currently call intersection
    geocoding).

Internally (at the matching stage, that is, at input to GMAddressMatcher
after being processed by an AddresssTransformation), ordinary addresses
are defined by a set of base address element values.  The house number
address element should be specified for proper location of the matched
point along a street centerline.  In contrast with ordinary addresses to
be geocoded, an intersection address consists of two complete sets of
base address elements for the primary street and the crossing street,
respectively.  The value of the house number address element can be
specified in both the street and intersecting street, but it is not used
in the location of the matched point.

The geocoding system provides two basic ways to specify intersections at
the user level:

1.  To define an input address format where there is an input address
    field with special address parsing rules, automatically
    disambiguating it as an ordinary address or an intersection address.
2.  To define an input address format where the crossing street is
    provided as an independent input address element.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Geocoding](131915.htm){target="_self"}                               |
|                                                                       |
| [Finding an Address](finding_an_address.htm){target="_self"}          |
|                                                                       |
| [Geocoding Multiple                                                   |
| Addresses](geocoding_multiple_addresses.htm){target="_self"}          |
+-----------------------------------------------------------------------+
