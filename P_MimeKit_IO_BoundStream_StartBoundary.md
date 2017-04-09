# BoundStream.StartBoundary Property 
 

Gets the start boundary offset of the underlying stream.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public long StartBoundary { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />The start boundary offset of the underlying stream.

## Remarks
The start boundary is the byte offset into the <a href="P_MimeKit_IO_BoundStream_BaseStream">BaseStream</a> that marks the beginning of the substream.

## See Also


#### Reference
<a href="T_MimeKit_IO_BoundStream">BoundStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />