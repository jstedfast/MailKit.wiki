# IMailService.IsConnected Property 
 

Get whether or not the service is currently connected.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
bool IsConnected { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the service connected; otherwise, `false`.

## Remarks

The IsConnected state is set to `true` immediately after one of the <a href="Overload_MailKit_IMailService_Connect.htm">Connect</a> methods succeeds and is not set back to `false` until either the client is disconnected via <a href="M_MailKit_IMailService_Disconnect">Disconnect(Boolean, CancellationToken)</a> or until a <a href="T_MailKit_ProtocolException">ProtocolException</a> is thrown while attempting to read or write to the underlying network socket.

When an <a href="T_MailKit_ProtocolException">ProtocolException</a> is caught, the connection state of the <a href="T_MailKit_IMailService">IMailService</a> should be checked before continuing.


## See Also


#### Reference
<a href="T_MailKit_IMailService">IMailService Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />