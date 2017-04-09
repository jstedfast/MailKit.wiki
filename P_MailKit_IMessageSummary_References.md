# IMessageSummary.References Property 
 

Gets the message-ids that the message references, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
MessageIdList References { get; }
```


#### Property Value
Type: <a href="T_MimeKit_MessageIdList">MessageIdList</a><br />The references.

## Remarks

Gets the message-ids that the message references, if available.

This property will only be set if the <a href="T_MailKit_MessageSummaryItems">References</a> flag is passed to <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>.


## See Also


#### Reference
<a href="T_MailKit_IMessageSummary">IMessageSummary Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />