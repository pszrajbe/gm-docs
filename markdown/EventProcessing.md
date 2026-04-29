# Event Processing

It has been difficult for .NET programmers to program against the
GeoMedia Objects when using events.  This section describes a set of
support objects that can be used to make event processing easier and
best practices to avoid problems.

### Support Objects

The following support objects have been made available for developers
needing to interact with GeoMedia events.  The set of objects is not all
encompassing but is the most commonly used.

AppDotNetSupport.dll

- ***GMApplicationEventPackage*** - sinks events from
  IGMApplicationEvents interface of Application CoClass

- ***DocSelectedObjectEventPackage*** -- sinks events from
  \_DDocSelectedObjectsEvents interface of DocSelectedObjects CoClass

- ***GMConnectionEventPackage*** -- sinks events from
  DGMConnectionEvents interface of Connection CoClass

- ***GMConnectionsEventPackage*** -- sinks events from
  DGMConnectionsEvents interface of Connections CoClass

- ***GMQueryFolderEventPackage*** -- sinks events from DGMQueryEvents
  interface of QueryFolder CoClass

PViewDotNetSupt.dll

- ***GMLegendEventPackage*** -- sinks events from \_ILegendEvents
  interface of Legend CoClass

PAFMDotNetSupt.dll

- ***GAttributeClassEventPackage*** -- sinks events from
  \_GAttributeClassEvents interface of GAttributeClass CoClass

-  ***GFeatureClassEventPackage*** -- sinks events from
  \_GFeatureClassEvents interface of GFeatureClass CoClass

LegendViewDotNetSupport.dll

- ***GMLegendViewCtlEventPackage*** -- sinks events from
  \_DGMLegendViewEvents interface of GMLegendView CoClass

### Best Practices

In the case that support objects have not been provided to simplify the
event process, it is highly recommended that when adding a reference to
a COM component that supports a source dispinterface that the property
of the added reference called \"[Embed Interop Types\" be set to True,
and this should be set to False if the COM object does not support a
source
dispinterface.]{style="font-size:11.0pt;font-family:\"Calibri\",sans-serif;
mso-fareast-font-family:Calibri;mso-fareast-theme-font:minor-latin;mso-bidi-font-family:
\"Times New Roman\";mso-ansi-language:EN-US;mso-fareast-language:EN-US;
mso-bidi-language:AR-SA"}
