# Header.Offset Property 
 

Gets the stream offset of the beginning of the header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Nullable<long> Offset { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>)<br />The stream offset.

## Remarks
If the offset is set, it refers to the byte offset where it was found in the stream it was parsed from.

## See Also


#### Reference
<a href="T_MimeKit_Header">Header Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />