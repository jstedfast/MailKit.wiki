# IMailService.IsAuthenticated Property 
 

Get whether or not the client is currently authenticated with the mail server.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
bool IsAuthenticated { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the client is authenticated; otherwise, `false`.

## Remarks

Gets whether or not the client is currently authenticated with the mail server.

To authenticate with the mail server, use one of the <a href="Overload_MailKit_MailService_Authenticate.htm">Authenticate</a> methods or any of the Async alternatives.


## See Also


#### Reference
<a href="T_MailKit_IMailService">IMailService Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />