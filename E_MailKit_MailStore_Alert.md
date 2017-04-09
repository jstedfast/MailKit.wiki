# MailStore.Alert Event
 

Occurs when a remote message store receives an alert message from the server.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public event EventHandler<AlertEventArgs> Alert
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_MailKit_AlertEventArgs">AlertEventArgs</a>)

#### Implements
<a href="E_MailKit_IMailStore_Alert">IMailStore.Alert</a><br />

## Remarks
The Alert event is raised whenever the mail server sends an alert message.

## See Also


#### Reference
<a href="T_MailKit_MailStore">MailStore Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />