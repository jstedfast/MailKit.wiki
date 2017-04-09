# MailTransport.MessageSent Event
 

Occurs when a message is successfully sent via the transport.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public event EventHandler<MessageSentEventArgs> MessageSent
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_MailKit_MessageSentEventArgs">MessageSentEventArgs</a>)

#### Implements
<a href="E_MailKit_IMailTransport_MessageSent">IMailTransport.MessageSent</a><br />

## Remarks
The MessageSent event will be emitted each time a message is successfully sent.

## See Also


#### Reference
<a href="T_MailKit_MailTransport">MailTransport Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />