# FilteredStream.Flush Method (CancellationToken)
 

Clears all buffers for this stream and causes any buffered data to be written to the underlying device.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Flush(
	CancellationToken cancellationToken
)
```


#### Parameters
&nbsp;<dl><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Implements
<a href="M_MimeKit_IO_ICancellableStream_Flush">ICancellableStream.Flush(CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream has been disposed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The stream does not support writing.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks
Flushes the state of all filters, writing any output to the underlying <a href="P_MimeKit_IO_FilteredStream_Source">Source</a> stream and then calling <a href="http://msdn2.microsoft.com/en-us/library/ke2cwez4" target="_blank">Flush()</a> on the <a href="P_MimeKit_IO_FilteredStream_Source">Source</a>.

## See Also


#### Reference
<a href="T_MimeKit_IO_FilteredStream">FilteredStream Class</a><br /><a href="Overload_MimeKit_IO_FilteredStream_Flush">Flush Overload</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />