# IMailFolder.AppendAsync Method (FormatOptions, IList(MimeMessage), IList(MessageFlags), IList(DateTimeOffset), CancellationToken, ITransferProgress)
 

Asynchronously append the specified messages to the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<IList<UniqueId>> AppendAsync(
	FormatOptions options,
	IList<MimeMessage> messages,
	IList<MessageFlags> flags,
	IList<DateTimeOffset> dates,
	CancellationToken cancellationToken = null,
	ITransferProgress progress = null
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_FormatOptions">MimeKit.FormatOptions</a><br />The formatting options.</dd><dt>messages</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MimeKit_MimeMessage">MimeMessage</a>)<br />The list of messages to append to the folder.</dd><dt>flags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_MessageFlags">MessageFlags</a>)<br />The message flags to use for each of the messages.</dd><dt>dates</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>)<br />The received dates to use for each of the messages.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd><dt>progress (Optional)</dt><dd>Type: <a href="T_MailKit_ITransferProgress">MailKit.ITransferProgress</a><br />The progress reporting mechanism.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>))<br />The UIDs of the appended messages, if available; otherwise an empty array.

## Remarks
Asynchronously appends the specified messages to the folder and returns the UniqueIds assigned to the messages.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_AppendAsync">AppendAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />