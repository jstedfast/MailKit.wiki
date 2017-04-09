# MailStore.EnableQuickResyncAsync Method 
 

Asynchronously enable the quick resynchronization feature.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public virtual Task EnableQuickResyncAsync(
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

#### Implements
<a href="M_MailKit_IMailStore_EnableQuickResyncAsync">IMailStore.EnableQuickResyncAsync(CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_MailStore">MailStore</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_MailStore">MailStore</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_MailStore">MailStore</a> is not authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Quick resynchronization needs to be enabled before selecting a folder.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The mail store does not support quick resynchronization.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_ProtocolException">ProtocolException</a></td><td>A protocol error occurred.</td></tr><tr><td><a href="T_MailKit_CommandException">CommandException</a></td><td>The command failed.</td></tr></table>

## Remarks

Enables quick resynchronization when a folder is opened using the <a href="M_MailKit_MailFolder_Open_1">Open(FolderAccess, UInt32, UInt64, IList(UniqueId), CancellationToken)</a> method.

If this feature is enabled, the <a href="E_MailKit_MailFolder_MessageExpunged">MessageExpunged</a> event is replaced with the <a href="E_MailKit_MailFolder_MessagesVanished">MessagesVanished</a> event.

This method needs to be called immediately after calling one of the <a href="Overload_MailKit_MailService_Authenticate.htm">Authenticate</a> methods, before opening any folders.


## See Also


#### Reference
<a href="T_MailKit_MailStore">MailStore Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />