# IMailFolder.SearchAsync Method (IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)
 

**Note: This API is now obsolete.**

Asynchronously search the subset of UIDs in the folder for messages matching the specified query, returning them in the preferred sort order.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use SortAsync(IList<UniqueId> uids, SearchQuery query, IList<OrderBy> orderBy, CancellationToken cancellationToken = default (CancellationToken)) instead.")]
Task<IList<UniqueId>> SearchAsync(
	IList<UniqueId> uids,
	SearchQuery query,
	IList<OrderBy> orderBy,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The subset of UIDs</dd><dt>query</dt><dd>Type: <a href="T_MailKit_Search_SearchQuery">MailKit.Search.SearchQuery</a><br />The search query.</dd><dt>orderBy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_Search_OrderBy">OrderBy</a>)<br />The sort order.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>))<br />An array of matching UIDs in the specified sort order.

## Remarks
The returned array of unique identifiers will be sorted in the preferred order and can be used with <a href="M_MailKit_IMailFolder_GetMessage">GetMessage(UniqueId, CancellationToken, ITransferProgress)</a>.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_SearchAsync">SearchAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />