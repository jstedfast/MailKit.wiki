# MetadataOptions.LongEntries Property 
 

Get the length of the longest metadata value.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public uint LongEntries { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />The length of the longest metadata value that exceeded the max size.

## Remarks
If the <a href="P_MailKit_MetadataOptions_MaxSize">MaxSize</a> property is specified, once the GetMetadata() call returns, the LongEntries property will be set to the length of the longest metadata value that exceeded the <a href="P_MailKit_MetadataOptions_MaxSize">MaxSize</a> limit, otherwise a value of `0` will be set.

## See Also


#### Reference
<a href="T_MailKit_MetadataOptions">MetadataOptions Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />