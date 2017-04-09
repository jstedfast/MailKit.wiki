# IMailFolder.FetchAsync Method (IList(UniqueId), UInt64, MessageSummaryItems, HashSet(String), CancellationToken)
 

Asynchronously fetch the message summaries for the specified message UIDs that have a higher mod-sequence value than the one specified.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<IList<IMessageSummary>> FetchAsync(
	IList<UniqueId> uids,
	ulong modseq,
	MessageSummaryItems items,
	HashSet<string> fields,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The UIDs.</dd><dt>modseq</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The mod-sequence value.</dd><dt>items</dt><dd>Type: <a href="T_MailKit_MessageSummaryItems">MailKit.MessageSummaryItems</a><br />The message summary items to fetch.</dd><dt>fields</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">System.Collections.Generic.HashSet</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The desired header fields.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_MailKit_IMessageSummary">IMessageSummary</a>))<br />An enumeration of summaries for the requested messages.

## Remarks

Asynchronously fetches the message summaries for the specified message UIDs that have a higher mod-sequence value than the one specified.

If the mail store supports quick resynchronization and the application has enabled this feature via <a href="M_MailKit_MailStore_EnableQuickResync">EnableQuickResync(CancellationToken)</a>, then this method will emit <a href="E_MailKit_IMailFolder_MessagesVanished">MessagesVanished</a> events for messages that have vanished since the specified mod-sequence value.

It should be noted that if another client has modified any message in the folder, the mail service may choose to return information that was not explicitly requested. It is therefore important to be prepared to handle both additional fields on a <a href="T_MailKit_IMessageSummary">IMessageSummary</a> for messages that were requested as well as summaries for messages that were not requested at all.


## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_FetchAsync">FetchAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />