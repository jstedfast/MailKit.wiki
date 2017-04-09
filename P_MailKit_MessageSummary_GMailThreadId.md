# MessageSummary.GMailThreadId Property 
 

Gets the GMail thread identifier, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Nullable<ulong> GMailThreadId { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a>)<br />The GMail thread identifier.

#### Implements
<a href="P_MailKit_IMessageSummary_GMailThreadId">IMessageSummary.GMailThreadId</a><br />

## Remarks

Gets the GMail thread identifier, if available.

This property will only be set if the <a href="T_MailKit_MessageSummaryItems">GMailThreadId</a> flag is passed to <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>.


## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />