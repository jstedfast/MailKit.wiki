# MailFolder.SearchAsync Method (SearchOptions, IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)
 

**Note: This API is now obsolete.**

Asynchronously sort messages matching the specified query.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use SortAsync(SearchOptions options, IList<UniqueId> uids, SearchQuery query, IList<OrderBy> orderBy, CancellationToken cancellationToken = default (CancellationToken)) instead.")]
public Task<SearchResults> SearchAsync(
	SearchOptions options,
	IList<UniqueId> uids,
	SearchQuery query,
	IList<OrderBy> orderBy,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MailKit_Search_SearchOptions">MailKit.Search.SearchOptions</a><br />The search options.</dd><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The subset of UIDs</dd><dt>query</dt><dd>Type: <a href="T_MailKit_Search_SearchQuery">MailKit.Search.SearchQuery</a><br />The search query.</dd><dt>orderBy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_Search_OrderBy">OrderBy</a>)<br />The sort order.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_MailKit_Search_SearchResults">SearchResults</a>)<br />The search results.

#### Implements
<a href="M_MailKit_IMailFolder_SearchAsync_2">IMailFolder.SearchAsync(SearchOptions, IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*uids* is `null`.

-or-

*query* is `null`.

-or-

*orderBy* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*uids* is empty.

-or-

One or more of the *uids* is invalid.

-or-

*orderBy* is empty.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>
One or more search terms in the *query* are not supported.

-or-

The server does not support the specified search options.

-or-

The server does not support sorting search results.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_IMailStore">IMailStore</a> is not authenticated.</td></tr><tr><td><a href="T_MailKit_FolderNotOpenException">FolderNotOpenException</a></td><td>The folder is not currently open.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_ProtocolException">ProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_CommandException">CommandException</a></td><td>The command failed.</td></tr></table>

## Remarks
Asynchronously searches the folder for messages matching the specified query, returning the search results in the specified sort order.

## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="Overload_MailKit_MailFolder_SearchAsync">SearchAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />