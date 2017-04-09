# IMailSpool.GetMessageHeadersAsync Method (Int32, Int32, CancellationToken)
 

Get the headers of the messages within the specified range.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<IList<HeaderList>> GetMessageHeadersAsync(
	int startIndex,
	int count,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the first message to get.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of messages to get.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_MimeKit_HeaderList">HeaderList</a>))<br />The headers of the messages within the specified range.

## Remarks
Gets the headers of the messages within the specified range.

## See Also


#### Reference
<a href="T_MailKit_IMailSpool">IMailSpool Interface</a><br /><a href="Overload_MailKit_IMailSpool_GetMessageHeadersAsync">GetMessageHeadersAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />