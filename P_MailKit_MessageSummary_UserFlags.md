# MessageSummary.UserFlags Property 
 

Gets the user-defined message flags, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public HashSet<string> UserFlags { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The user-defined message flags.

#### Implements
<a href="P_MailKit_IMessageSummary_UserFlags">IMessageSummary.UserFlags</a><br />

## Remarks

Gets the user-defined message flags, if available.

This property will only be set if the <a href="T_MailKit_MessageSummaryItems">Flags</a> flag is passed to <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>.


## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />