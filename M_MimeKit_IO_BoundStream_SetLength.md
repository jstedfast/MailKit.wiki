# BoundStream.SetLength Method 
 

Sets the length of the stream.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override void SetLength(
	long value
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The desired length of the stream in bytes.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream has been disposed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The stream does not support setting the length.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks
Updates the <a href="P_MimeKit_IO_BoundStream_EndBoundary">EndBoundary</a> to be <a href="P_MimeKit_IO_BoundStream_StartBoundary">StartBoundary</a> plus the specified new length. If the <a href="P_MimeKit_IO_BoundStream_BaseStream">BaseStream</a> needs to be grown to allow this, then the length of the <a href="P_MimeKit_IO_BoundStream_BaseStream">BaseStream</a> will also be updated.

## See Also


#### Reference
<a href="T_MimeKit_IO_BoundStream">BoundStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />