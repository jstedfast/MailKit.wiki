# MessageSummary.IsReply Property 
 

Gets whether or not the message is a reply.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public bool IsReply { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the message is a reply; otherwise, `false`.

#### Implements
<a href="P_MailKit_IMessageSummary_IsReply">IMessageSummary.IsReply</a><br />

## Remarks
This value should be based on whether the message subject contained any "Re:" or "Fwd:" prefixes.

## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />