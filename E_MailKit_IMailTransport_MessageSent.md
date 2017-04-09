# IMailTransport.MessageSent Event
 

Occurs when a message is successfully sent via the transport.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
event EventHandler<MessageSentEventArgs> MessageSent
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_MailKit_MessageSentEventArgs">MessageSentEventArgs</a>)

## Remarks
The MessageSent event will be emitted each time a message is successfully sent.

## See Also


#### Reference
<a href="T_MailKit_IMailTransport">IMailTransport Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />