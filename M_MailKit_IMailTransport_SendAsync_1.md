# IMailTransport.SendAsync Method (FormatOptions, MimeMessage, CancellationToken, ITransferProgress)
 

Asynchronously send the specified message.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task SendAsync(
	FormatOptions options,
	MimeMessage message,
	CancellationToken cancellationToken = null,
	ITransferProgress progress = null
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_FormatOptions">MimeKit.FormatOptions</a><br />The formatting options.</dd><dt>message</dt><dd>Type: <a href="T_MimeKit_MimeMessage">MimeKit.MimeMessage</a><br />The message.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd><dt>progress (Optional)</dt><dd>Type: <a href="T_MailKit_ITransferProgress">MailKit.ITransferProgress</a><br />The progress reporting mechanism.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

## Remarks

Asynchronously sends the specified message.

The sender address is determined by checking the following message headers (in order of precedence): Resent-Sender, Resent-From, Sender, and From.

If either the Resent-Sender or Resent-From addresses are present, the recipients are collected from the Resent-To, Resent-Cc, and Resent-Bcc headers, otherwise the To, Cc, and Bcc headers are used.


## See Also


#### Reference
<a href="T_MailKit_IMailTransport">IMailTransport Interface</a><br /><a href="Overload_MailKit_IMailTransport_SendAsync">SendAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />