# IMailFolder.ThreadAsync Method (IList(UniqueId), ThreadingAlgorithm, SearchQuery, CancellationToken)
 

Asynchronously thread the messages in the folder that match the search query using the specified threading algorithm.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<IList<MessageThread>> ThreadAsync(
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

## Remarks
The <a href="P_MailKit_MessageThread_UniqueId">UniqueId</a> can be used with methods such as <a href="M_MailKit_IMailFolder_GetMessage">GetMessage(UniqueId, CancellationToken, ITransferProgress)</a>.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_ThreadAsync">ThreadAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />