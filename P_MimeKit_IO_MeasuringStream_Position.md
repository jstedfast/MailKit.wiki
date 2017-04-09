# MeasuringStream.Position Property 
 

Gets or sets the current position within the stream.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override long Position { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />The position of the stream.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The stream does not support seeking.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream has been disposed.</td></tr></table>

## Remarks
Since it is possible to seek within a <a href="T_MimeKit_IO_MeasuringStream">MeasuringStream</a>, it is possible that the position will not always be identical to the length of the stream, but typically it will be.

## See Also


#### Reference
<a href="T_MimeKit_IO_MeasuringStream">MeasuringStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />