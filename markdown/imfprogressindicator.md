### IMFProgressIndicator Object (Keigan Grid) {#t381108 .heading3}

The IMFProgressIndicator object provides an estimate of the proportion
of an operation or process that is complete, and allows the user to
cancel the operation or process before completion.

## Properties {#p35163372 .heading2 fragmentid="900"}

- [[Cancel](cancel.htm "Cancel Property (IMFProgressIndicator - Keigan Grid)"){#h383747
  .jumptemplate target="_self"}]{#p35163373}

The Cancel property is a Boolean flag, indicating whether the operation
should be cancelled.

## Methods {#p35163375 .heading2 fragmentid="58763"}

- [[Status](status_kg_mfenginelib_imfprogressindicatorobject_m.htm "Status Method (IMFProgressIndicator - Keigan Grid)"){#h383748
  .jumptemplate target="_self"}]{#p35163376}

The Status method provides numerical values representing the amount of
the operation that is completed, and the total completion of the
operation.

## Remarks {#p35163378 .heading2 fragmentid="146480"}

This code sample illustrates one way to use the IMFProgressIndicator
object.

``` {#p35163380 .preformatted-small fragmentid="492475"}
Option Explicit
```

``` {#p35163381 .preformatted-small fragmentid="1"}
```

``` {#p35163382 .preformatted-small fragmentid="1364461"}
Implements IMFProgressIndicator
```

``` {#p35163383 .preformatted-small fragmentid="1"}
```

``` {#p35163384 .preformatted-small fragmentid="1364462"}
Private IsCancelled As Boolean
```

``` {#p35163385 .preformatted-small fragmentid="1"}
```

``` {#p35163386 .preformatted-small fragmentid="1364463"}
'   If the button marked "Cancel" is pressed, this code will execute
```

``` {#p35163387 .preformatted-small fragmentid="1364464"}
'   Next time IMFProgressIndicator_Cancel is called by the operation/translator
```

``` {#p35163388 .preformatted-small fragmentid="1364465"}
'   IsCancelled will be true, so IMFProgressIndicator_Cancel will return true
```

``` {#p35163389 .preformatted-small fragmentid="1364466"}
Private Sub cmdCancel_Click()
```

``` {#p35163390 .preformatted-small fragmentid="1364467"}
       IsCancelled = True
```

``` {#p35163391 .preformatted-small fragmentid="73224"}
End Sub
```

``` {#p35163392 .preformatted-small fragmentid="1"}
```

``` {#p35163393 .preformatted-small fragmentid="1364468"}
Private Property Get IMFProgressIndicator_Cancel() As Boolean
```

``` {#p35163394 .preformatted-small fragmentid="1364469"}
       IMFProgressIndicator_Cancel = IsCancelled
```

``` {#p35163395 .preformatted-small fragmentid="439103"}
End Property
```

``` {#p35163396 .preformatted-small fragmentid="1"}
```

``` {#p35163397 .preformatted-small fragmentid="1364470"}
'   Display the progress in debug window and ProgressBar named "prgProgress"
```

``` {#p35163398 .preformatted-small fragmentid="1364471"}
Private Sub IMFProgressIndicator_Status(ByVal EstimatedAmountComplete 
```

``` {#p35163399 .preformatted-small fragmentid="1364472"}
As Long, ByVal TotalAmount As Long)
```

``` {#p35163400 .preformatted-small fragmentid="1364473"}
       prgProgress.Max = TotalAmount
```

``` {#p35163401 .preformatted-small fragmentid="1364474"}
       prgProgress.Value = EstimatedAmountComplete
```

``` {#p35163402 .preformatted-small fragmentid="1"}
```

``` {#p35163403 .preformatted-small fragmentid="1364475"}
       Debug.Print "Completed " & EstimatedAmountComplete & " of " & TotalAmount 
```

``` {#p35163404 .preformatted-small fragmentid="1364476"}
& " steps."
```

``` {#p35163405 .preformatted-small fragmentid="1"}
```

``` {#p35163406 .preformatted-small fragmentid="1364477"}
'   Allow events to be acknowledged
```

``` {#p35163407 .preformatted-small fragmentid="1364478"}
'   In this case, the pressing of the "Cancel" button
```

``` {#p35163408 .preformatted-small fragmentid="1364479"}
       DoEvents
```

``` {#p35163409 .preformatted-small fragmentid="73224"}
End Sub
```

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
