# MessageThread.Children Property 
 

Gets the children.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public IList<MessageThread> Children { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_MailKit_MessageThread">MessageThread</a>)<br />The children.

## Remarks
Each child represents a reply to the message referenced by <a href="P_MailKit_MessageThread_UniqueId">UniqueId</a>.

## See Also


#### Reference
<a href="T_MailKit_MessageThread">MessageThread Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />