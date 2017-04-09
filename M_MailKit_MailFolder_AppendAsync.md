# MailFolder.AppendAsync Method (FormatOptions, MimeMessage, MessageFlags, DateTimeOffset, CancellationToken, ITransferProgress)
 

Asynchronously append the specified message to the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public virtual Task<Nullable<UniqueId>> AppendAsync(
	FormatOptions options,
	MimeMessage message,
	MessageFlags flags,
	DateTimeOffset date,
	CancellationToken cancellationToken = null,
	ITransferProgress progress = null
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_FormatOptions">MimeKit.FormatOptions</a><br />The formatting options.</dd><dt>message</dt><dd>Type: <a href="T_MimeKit_MimeMessage">MimeKit.MimeMessage</a><br />The message.</dd><dt>flags</dt><dd>Type: <a href="T_MailKit_MessageFlags">MailKit.MessageFlags</a><br />The message flags.</dd><dt>date</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />The received date of the message.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd><dt>progress (Optional)</dt><dd>Type: <a href="T_MailKit_ITransferProgress">MailKit.ITransferProgress</a><br />The progress reporting mechanism.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="T_MailKit_UniqueId">UniqueId</a>))<br />The UID of the appended message, if available; otherwise, `null`.

#### Implements
<a href="M_MailKit_IMailFolder_AppendAsync">IMailFolder.AppendAsync(FormatOptions, MimeMessage, MessageFlags, DateTimeOffset, CancellationToken, ITransferProgress)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*message* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> is not authenticated.</td></tr><tr><td><a href="T_MailKit_FolderNotFoundException">FolderNotFoundException</a></td><td>The <a href="T_MailKit_MailFolder">MailFolder</a> does not exist.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Internationalized formatting was requested but has not been enabled.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Internationalized formatting was requested but is not supported by the server.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_ProtocolException">ProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_CommandException">CommandException</a></td><td>The command failed.</td></tr></table>

## Remarks
Asynchronously appends the specified message to the folder and returns the UniqueId assigned to the message.

## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="Overload_MailKit_MailFolder_AppendAsync">AppendAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />