# ICancellableStream.Read Method 
 

Reads a sequence of bytes from the stream and advances the position within the stream by the number of bytes read.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
int Read(
	byte[] buffer,
	int offset,
	int count,
	CancellationToken cancellationToken
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The buffer to read data into.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The offset into the buffer to start reading data.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to read.</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The total number of bytes read into the buffer. This can be less than the number of bytes requested if that many bytes are not currently available, or zero (0) if the end of the stream has been reached.

## Remarks

When a custom stream implementation also implements this interface, the <a href="T_MimeKit_MimeParser">MimeParser</a> will opt to use this interface instead of the normal <a href="http://msdn2.microsoft.com/en-us/library/29tb55d8" target="_blank">Read(Byte[], Int32, Int32)</a> API to read data from the stream.

This is really useful when parsing a message or other MIME entity directly from a network-based stream.


## See Also


#### Reference
<a href="T_MimeKit_IO_ICancellableStream">ICancellableStream Interface</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />