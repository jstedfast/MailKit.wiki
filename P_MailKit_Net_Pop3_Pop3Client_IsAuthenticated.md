# Pop3Client.IsAuthenticated Property 
 

Get whether or not the client is currently authenticated with the POP3 server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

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

Gets whether or not the client is currently authenticated with the POP3 server.

To authenticate with the POP3 server, use one of the <a href="Overload_MailKit_Net_Pop3_Pop3Client_Authenticate.htm">Authenticate</a> methods.


## See Also


#### Reference
<a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client Class</a><br /><a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />