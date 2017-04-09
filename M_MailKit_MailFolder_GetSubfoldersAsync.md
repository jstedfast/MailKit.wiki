# MailFolder.GetSubfoldersAsync Method (StatusItems, Boolean, CancellationToken)
 

Asynchronously get the subfolders.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public virtual Task<IEnumerable<IMailFolder>> GetSubfoldersAsync(
	StatusItems items,
	bool subscribedOnly = false,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="T_MailKit_StatusItems">MailKit.StatusItems</a><br />The status items to pre-populate.</dd><dt>subscribedOnly (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, only subscribed folders will be listed.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MailKit_IMailFolder">IMailFolder</a>))<br />The subfolders.

#### Implements
<a href="M_MailKit_IMailFolder_GetSubfoldersAsync">IMailFolder.GetSubfoldersAsync(StatusItems, Boolean, CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> is not authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_ProtocolException">ProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_CommandException">CommandException</a></td><td>The command failed.</td></tr></table>

## Remarks

Asynchronously gets the subfolders as well as queries the server for the status of the requested items.

When the *items* argument is non-empty, this has the equivalent functionality of calling <a href="M_MailKit_MailFolder_GetSubfoldersAsync_1">GetSubfoldersAsync(Boolean, CancellationToken)</a> and then calling <a href="M_MailKit_MailFolder_StatusAsync">StatusAsync(StatusItems, CancellationToken)</a> on each of the returned folders.


## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="Overload_MailKit_MailFolder_GetSubfoldersAsync">GetSubfoldersAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />