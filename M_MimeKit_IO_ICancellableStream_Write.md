# ICancellableStream.Write Method 
 

Writes a sequence of bytes to the stream and advances the current position within this stream by the number of bytes written.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
void Write(
	byte[] buffer,
	int offset,
	int count,
	CancellationToken cancellationToken
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The buffer to write.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The offset of the first byte to write.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to write.</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token</dd></dl>

## Remarks

When a custom stream implementation also implements this interface, writing a <a href="T_MimeKit_MimeMessage">MimeMessage</a> or <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the custom stream will opt to use this interface instead of the normal <a href="http://msdn2.microsoft.com/en-us/library/xsfehx6h" target="_blank">Write(Byte[], Int32, Int32)</a> API to write data to the stream.

This is really useful when writing a message or other MIME entity directly to a network-based stream.


## See Also


#### Reference
<a href="T_MimeKit_IO_ICancellableStream">ICancellableStream Interface</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />