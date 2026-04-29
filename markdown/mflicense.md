### MFLicense Object (Keigan Grid) {#t381355 .heading3}

The MFLicense object verifies the validity of a Keigan Systems-supplied
key, allowing the installation and use of an application created using
Keigan Grid objects.

When an application is created using Keigan Grid objects, an
alphanumeric key, unique to the application, must be obtained from
Keigan Systems. The Context property of the MFLicense object must be set
to this character string. When the application is installed, a check is
run, verifying that the installation information is consistent with the
key. If validation occurs, the installation will be successful and
result in a usable application.

## Properties {#p35215706 .heading2 fragmentid="900"}

- [[Context](context.htm "Context Property (MFLicense - Keigan Grid)"){#h384106
  .jumptemplate target="_self"}]{#p35215707}

The Context property defines a key unique to the application, which must
be validated in order for the application to be used.

## Methods {#p35215709 .heading2 fragmentid="58763"}

There are no methods associated with the MFLicense object.

## Remarks {#p35215711 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
