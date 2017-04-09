# IMailSpool.GetMessageAsync Method (Int32, CancellationToken, ITransferProgress)
 

Asynchronously get the message at the specified index.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<MimeMessage> GetMessageAsync(
	int index,
	CancellationToken cancellationToken = null,
	ITransferProgress progress = null
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the message.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd><dt>progress (Optional)</dt><dd>Type: <a href="T_MailKit_ITransferProgress">MailKit.ITransferProgress</a><br />The progress reporting mechanism.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_MimeKit_MimeMessage">MimeMessage</a>)<br />The message.

## Remarks
Asynchronously gets the message at the specified index.

## See Also


#### Reference
<a href="T_MailKit_IMailSpool">IMailSpool Interface</a><br /><a href="Overload_MailKit_IMailSpool_GetMessageAsync">GetMessageAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />