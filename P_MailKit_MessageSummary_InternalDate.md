# MessageSummary.InternalDate Property 
 

Gets the internal date of the message (i.e. the "received" date), if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Nullable<DateTimeOffset> InternalDate { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>)<br />The internal date of the message.

#### Implements
<a href="P_MailKit_IMessageSummary_InternalDate">IMessageSummary.InternalDate</a><br />

## Remarks

Gets the internal date of the message (i.e. the "received" date), if available.

This property will only be set if the <a href="T_MailKit_MessageSummaryItems">InternalDate</a> flag is passed to <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>.


## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />