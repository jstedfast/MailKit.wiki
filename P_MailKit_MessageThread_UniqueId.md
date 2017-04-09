# MessageThread.UniqueId Property 
 

Gets the unique identifier of the message.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Nullable<UniqueId> UniqueId { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The unique identifier.

## Remarks
The unique identifier may be `null` if the message is missing from the <a href="T_MailKit_IMailFolder">IMailFolder</a> or did not match the <a href="T_MailKit_Search_SearchQuery">SearchQuery</a>.

## See Also


#### Reference
<a href="T_MailKit_MessageThread">MessageThread Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />