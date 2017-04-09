# IMessageSummary.GMailLabels Property 
 

Gets the list of GMail labels, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
IList<string> GMailLabels { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The GMail labels.

## Remarks

Gets the list of GMail labels, if available.

This property will only be set if the <a href="T_MailKit_MessageSummaryItems">GMailLabels</a> flag is passed to <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>.


## See Also


#### Reference
<a href="T_MailKit_IMessageSummary">IMessageSummary Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />