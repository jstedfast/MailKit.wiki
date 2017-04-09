# MeasuringStream.SetLength Method 
 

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
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*value* is out of range.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream has been disposed.</td></tr></table>

## Remarks
Sets the <a href="P_MimeKit_IO_MeasuringStream_Length">Length</a> to the specified value and updates <a href="P_MimeKit_IO_MeasuringStream_Position">Position</a> to the specified value if (and only if) the current position is greater than the new length value.

## See Also


#### Reference
<a href="T_MimeKit_IO_MeasuringStream">MeasuringStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />