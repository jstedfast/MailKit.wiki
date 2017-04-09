# MeasuringStream.Seek Method 
 

Sets the position within the current stream.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override long Seek(
	long offset,
	SeekOrigin origin
)
```


#### Parameters
&nbsp;<dl><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The offset into the stream relative to the *origin*.</dd><dt>origin</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">System.IO.SeekOrigin</a><br />The origin to seek from.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />The new position within the stream.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*origin* is not a valid <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream has been disposed.</td></tr></table>

## Remarks
Updates the <a href="P_MimeKit_IO_MeasuringStream_Position">Position</a> within the stream.

## See Also


#### Reference
<a href="T_MimeKit_IO_MeasuringStream">MeasuringStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />