# IMailSpool.GetStreamsAsync Method (Int32, Int32, Boolean, CancellationToken, ITransferProgress)
 

Asynchronously get the message or header streams within the specified range.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<IList<Stream>> GetStreamsAsync(
	int startIndex,
	int count,
	bool headersOnly = false,
	CancellationToken cancellationToken = null,
	ITransferProgress progress = null
)
```


#### Parameters
&nbsp;<dl><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the first stream to get.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of streams to get.</dd><dt>headersOnly (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if only the headers should be retrieved; otherwise, `false`.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd><dt>progress (Optional)</dt><dd>Type: <a href="T_MailKit_ITransferProgress">MailKit.ITransferProgress</a><br />The progress reporting mechanism.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>))<br />The messages.

## Remarks
Asynchronously gets the message or header streams within the specified range.

## See Also


#### Reference
<a href="T_MailKit_IMailSpool">IMailSpool Interface</a><br /><a href="Overload_MailKit_IMailSpool_GetStreamsAsync">GetStreamsAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />