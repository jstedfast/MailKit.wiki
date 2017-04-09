# ImapClient.IsAuthenticated Property 
 

Get whether or not the client is currently authenticated with the IMAP server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override bool IsAuthenticated { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the client is connected; otherwise, `false`.

#### Implements
<a href="P_MailKit_IMailService_IsAuthenticated">IMailService.IsAuthenticated</a><br />

## Remarks

Gets whether or not the client is currently authenticated with the IMAP server.

To authenticate with the IMAP server, use one of the <a href="Overload_MailKit_Net_Imap_ImapClient_Authenticate.htm">Authenticate</a> methods.


## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapClient">ImapClient Class</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />