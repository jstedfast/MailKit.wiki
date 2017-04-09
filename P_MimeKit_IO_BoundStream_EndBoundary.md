# BoundStream.EndBoundary Property 
 

Gets the end boundary offset of the underlying stream.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public long EndBoundary { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />The end boundary offset of the underlying stream.

## Remarks
The end boundary is the byte offset into the <a href="P_MimeKit_IO_BoundStream_BaseStream">BaseStream</a> that marks the end of the substream. If the value is less than 0, then the end of the stream is treated as unbound.

## See Also


#### Reference
<a href="T_MimeKit_IO_BoundStream">BoundStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />