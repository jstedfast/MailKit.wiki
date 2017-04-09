# MailFolder.ExpungeAsync Method (IList(UniqueId), CancellationToken)
 

Asynchronously expunge the specified uids, permanently removing them from the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public virtual Task ExpungeAsync(
	IList<UniqueId> uids,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The message uids.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

#### Implements
<a href="M_MailKit_IMailFolder_ExpungeAsync">IMailFolder.ExpungeAsync(IList(UniqueId), CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*uids* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>One or more of the *uids* is invalid.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> is not authenticated.</td></tr><tr><td><a href="T_MailKit_FolderNotOpenException">FolderNotOpenException</a></td><td>The folder is not currently open in read-write mode.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_ProtocolException">ProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_CommandException">CommandException</a></td><td>The command failed.</td></tr></table>

## Remarks

Asynchronously expunges the specified uids, permanently removing them from the folder.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Normally, an <a href="E_MailKit_MailFolder_MessageExpunged">MessageExpunged</a> event will be emitted for each message that is expunged. However, if the mail store supports the quick resynchronization feature and it has been enabled via the <a href="M_MailKit_MailStore_EnableQuickResync">EnableQuickResync(CancellationToken)</a> method, then the <a href="E_MailKit_MailFolder_MessagesVanished">MessagesVanished</a> event will be emitted rather than the <a href="E_MailKit_MailFolder_MessageExpunged">MessageExpunged</a> event.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="Overload_MailKit_MailFolder_ExpungeAsync">ExpungeAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />