# IMailFolder.GetBodyPartAsync Method (Int32, BodyPart, Boolean, CancellationToken, ITransferProgress)
 

Asynchronously get the specified body part.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<MimeEntity> GetBodyPartAsync(
	int index,
	BodyPart part,
	bool headersOnly,
	CancellationToken cancellationToken = null,
	ITransferProgress progress = null
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the message.</dd><dt>part</dt><dd>Type: <a href="T_MailKit_BodyPart">MailKit.BodyPart</a><br />The body part.</dd><dt>headersOnly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if only the headers should be downloaded; otherwise, `false`></dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd><dt>progress (Optional)</dt><dd>Type: <a href="T_MailKit_ITransferProgress">MailKit.ITransferProgress</a><br />The progress reporting mechanism.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_MimeKit_MimeEntity">MimeEntity</a>)<br />The body part.

## Remarks
Asynchronously gets the specified body part.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_GetBodyPartAsync">GetBodyPartAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />