# RtfCompressedToRtf.IsValidCrc32 Property 
 

Gets a value indicating whether the crc32 is valid.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool IsValidCrc32 { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the crc32 is valid; otherwise, `false`.

## Remarks
Until all data has been processed, this property will always return `false`.

## See Also


#### Reference
<a href="T_MimeKit_Tnef_RtfCompressedToRtf">RtfCompressedToRtf Class</a><br /><a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />