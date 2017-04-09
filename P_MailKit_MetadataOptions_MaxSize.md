# MetadataOptions.MaxSize Property 
 

Get or set the max size of the metadata tags to request.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Nullable<uint> MaxSize { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>)<br />The size of the max.

## Remarks
When specified, the MaxSize property is used to filter the metadata tags returned by the GetMetadata() call to only those with a value shorter than the max size specified.

## See Also


#### Reference
<a href="T_MailKit_MetadataOptions">MetadataOptions Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />