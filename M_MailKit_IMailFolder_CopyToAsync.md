# IMailFolder.CopyToAsync Method (UniqueId, IMailFolder, CancellationToken)
 

Asynchronously copy the specified message to the destination folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<Nullable<UniqueId>> CopyToAsync(
	UniqueId uid,
	IMailFolder destination,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The UID of the message to copy.</dd><dt>destination</dt><dd>Type: <a href="T_MailKit_IMailFolder">MailKit.IMailFolder</a><br />The destination folder.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="T_MailKit_UniqueId">UniqueId</a>))<br />The UID of the message in the destination folder, if available; otherwise, `null`.

## Remarks
Asynchronously copies the specified message to the destination folder.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_CopyToAsync">CopyToAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />