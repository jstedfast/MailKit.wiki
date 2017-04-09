# ChainedStream.Flush Method 
 

Clears all buffers for this stream and causes any buffered data to be written to the underlying device.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override void Flush()
```


## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream has been disposed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The stream does not support writing.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks
If all of the child streams support writing, then the current child stream will be flushed.

## See Also


#### Reference
<a href="T_MimeKit_IO_ChainedStream">ChainedStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />