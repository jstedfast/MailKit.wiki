# ImapClient.IsConnected Property 
 

Get whether or not the client is currently connected to an IMAP server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override bool IsConnected { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the client is connected; otherwise, `false`.

#### Implements
<a href="P_MailKit_IMailService_IsConnected">IMailService.IsConnected</a><br />

## Remarks

The IsConnected state is set to `true` immediately after one of the <a href="Overload_MailKit_Net_Imap_ImapClient_Connect.htm">Connect</a> methods succeeds and is not set back to `false` until either the client is disconnected via <a href="M_MailKit_Net_Imap_ImapClient_Disconnect">Disconnect(Boolean, CancellationToken)</a> or until an <a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a> is thrown while attempting to read or write to the underlying network socket.

When an <a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a> is caught, the connection state of the <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> should be checked before continuing.


## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapClient">ImapClient Class</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />