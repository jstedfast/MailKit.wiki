# IMailFolder.Search Method (SearchOptions, IList(UniqueId), SearchQuery, CancellationToken)
 

Searches the subset of UIDs in the folder for messages matching the specified query.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
SearchResults Search(
	SearchOptions options,
	IList<UniqueId> uids,
	SearchQuery query,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MailKit_Search_SearchOptions">MailKit.Search.SearchOptions</a><br />The search options.</dd><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The subset of UIDs</dd><dt>query</dt><dd>Type: <a href="T_MailKit_Search_SearchQuery">MailKit.Search.SearchQuery</a><br />The search query.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_SearchResults">SearchResults</a><br />The search results.

## Remarks
Searches the fsubset of UIDs in the folder for messages matching the specified query, returning only the specified search results.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_Search">Search Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />