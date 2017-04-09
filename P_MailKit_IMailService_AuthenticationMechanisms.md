# IMailService.AuthenticationMechanisms Property 
 

Get the authentication mechanisms supported by the message service.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
HashSet<string> AuthenticationMechanisms { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The supported authentication mechanisms.

## Remarks
The authentication mechanisms are queried durring the <a href="M_MailKit_IMailService_Connect">Connect(String, Int32, SecureSocketOptions, CancellationToken)</a> method.

## See Also


#### Reference
<a href="T_MailKit_IMailService">IMailService Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />