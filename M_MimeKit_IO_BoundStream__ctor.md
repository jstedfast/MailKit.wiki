# BoundStream Constructor 
 

Initializes a new instance of the <a href="T_MimeKit_IO_BoundStream">BoundStream</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public BoundStream(
	Stream baseStream,
	long startBoundary,
	long endBoundary,
	bool leaveOpen
)
```


#### Parameters
&nbsp;<dl><dt>baseStream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The underlying stream.</dd><dt>startBoundary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The offset in the base stream that will mark the start of this substream.</dd><dt>endBoundary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The offset in the base stream that will mark the end of this substream.</dd><dt>leaveOpen</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to leave the baseStream open after the <a href="T_MimeKit_IO_BoundStream">BoundStream</a> is disposed; otherwise, `false`.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*baseStream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>
*startBoundary* is less than zero.

-or-

*endBoundary* is greater than or equal to zero -and- is less than *startBoundary*.</td></tr></table>

## Remarks
If the *endBoundary* is less than `0`, then the end of the stream is unbounded.

## See Also


#### Reference
<a href="T_MimeKit_IO_BoundStream">BoundStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />