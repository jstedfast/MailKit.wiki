# MessageSummary.Size Property 
 

Gets the size of the message, in bytes, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Nullable<uint> Size { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>)<br />The size of the message.

#### Implements
<a href="P_MailKit_IMessageSummary_Size">IMessageSummary.Size</a><br />

## Remarks

Gets the size of the message, in bytes, if available.

This property will only be set if the <a href="T_MailKit_MessageSummaryItems">Size</a> flag is passed to <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>.


## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />