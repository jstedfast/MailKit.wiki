# FlowedToText.DeleteSpace Property 
 

Get or set whether the trailing space on a wrapped line should be deleted.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool DeleteSpace { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the trailing space on a wrapped line should be deleted; otherwise, `false`.

## Remarks

Gets or sets whether the trailing space on a wrapped line should be deleted.

The flowed text format defines a Content-Type parameter called "delsp" which can have a value of "yes" or "no". If the parameter exists and the value is "yes", then DeleteSpace should be set to `true`, otherwise DeleteSpace should be set to false.


## See Also


#### Reference
<a href="T_MimeKit_Text_FlowedToText">FlowedToText Class</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />