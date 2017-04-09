# BoundStream.Length Property 
 

Gets the length of the stream, in bytes.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override long Length { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />The length of the stream in bytes.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The stream does not support seeking.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream has been disposed.</td></tr></table>

## Remarks
If the <a href="P_MimeKit_IO_BoundStream_EndBoundary">EndBoundary</a> property is greater than or equal to `0`, then the length will be calculated by subtracting the <a href="P_MimeKit_IO_BoundStream_StartBoundary">StartBoundary</a> from the <a href="P_MimeKit_IO_BoundStream_EndBoundary">EndBoundary</a>. If the end of the stream is unbound, then the <a href="P_MimeKit_IO_BoundStream_StartBoundary">StartBoundary</a> will be subtracted from the length of the <a href="P_MimeKit_IO_BoundStream_BaseStream">BaseStream</a>.

## See Also


#### Reference
<a href="T_MimeKit_IO_BoundStream">BoundStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />