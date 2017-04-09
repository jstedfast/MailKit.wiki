# MeasuringStream.Write Method 
 

Writes a sequence of bytes to the stream and advances the current position within this stream by the number of bytes written.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override void Write(
	byte[] buffer,
	int offset,
	int count
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The buffer to write.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The offset of the first byte to write.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to write.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>
*offset* is less than zero or greater than the length of *buffer*.

-or-

The *buffer* is not large enough to contain *count* bytes starting at the specified *offset*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream has been disposed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The stream does not support writing.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks
Increments the <a href="P_MimeKit_IO_MeasuringStream_Position">Position</a> property by the number of bytes written. If the updated position is greater than the current length of the stream, then the <a href="P_MimeKit_IO_MeasuringStream_Length">Length</a> property will be updated to be identical to the position.

## See Also


#### Reference
<a href="T_MimeKit_IO_MeasuringStream">MeasuringStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />