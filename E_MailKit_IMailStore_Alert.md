# IMailStore.Alert Event
 

Occurs when a remote message store receives an alert message from the server.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
event EventHandler<AlertEventArgs> Alert
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_MailKit_AlertEventArgs">AlertEventArgs</a>)

## Remarks
Some implementations, such as <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a>, will emit Alert events when they receive alert messages from the server.

## See Also


#### Reference
<a href="T_MailKit_IMailStore">IMailStore Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />