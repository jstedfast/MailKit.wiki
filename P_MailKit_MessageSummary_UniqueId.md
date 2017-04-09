# MessageSummary.UniqueId Property 
 

Gets the unique identifier of the message, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public UniqueId UniqueId { get; set; }
```


#### Property Value
Type: <a href="T_MailKit_UniqueId">UniqueId</a><br />The uid of the message.

#### Implements
<a href="P_MailKit_IMessageSummary_UniqueId">IMessageSummary.UniqueId</a><br />

## Remarks

Gets the unique identifier of the message, if available.

This property will only be set if the <a href="T_MailKit_MessageSummaryItems">UniqueId</a> flag is passed to <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>.


## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />