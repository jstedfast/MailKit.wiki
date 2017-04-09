# MailFolder.ThreadAsync Method (IList(UniqueId), ThreadingAlgorithm, SearchQuery, CancellationToken)
 

Asynchronously thread the messages in the folder that match the search query using the specified threading algorithm.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public virtual Task<IList<MessageThread>> ThreadAsync(
	IList<UniqueId> uids,
	ThreadingAlgorithm algorithm,
	SearchQuery query,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The subset of UIDs</dd><dt>algorithm</dt><dd>Type: <a href="T_MailKit_ThreadingAlgorithm">MailKit.ThreadingAlgorithm</a><br />The threading algorithm to use.</dd><dt>query</dt><dd>Type: <a href="T_MailKit_Search_SearchQuery">MailKit.Search.SearchQuery</a><br />The search query.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_MailKit_MessageThread">MessageThread</a>))<br />An array of message threads.

#### Implements
<a href="M_MailKit_IMailFolder_ThreadAsync_1">IMailFolder.ThreadAsync(IList(UniqueId), ThreadingAlgorithm, SearchQuery, CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*algorithm* is not supported.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*uids* is `null`.

-or-

*query* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*uids* is empty.

-or-

One or more of the *uids* is invalid.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>
One or more search terms in the *query* are not supported.

-or-

The server does not support threading search results.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> is not authenticated.</td></tr><tr><td><a href="T_MailKit_FolderNotOpenException">FolderNotOpenException</a></td><td>The folder is not currently open.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_ProtocolException">ProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_CommandException">CommandException</a></td><td>The command failed.</td></tr></table>

## Remarks
The <a href="P_MailKit_MessageThread_UniqueId">UniqueId</a> can be used with methods such as <a href="M_MailKit_IMailFolder_GetMessage">GetMessage(UniqueId, CancellationToken, ITransferProgress)</a>.

## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="Overload_MailKit_MailFolder_ThreadAsync">ThreadAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />