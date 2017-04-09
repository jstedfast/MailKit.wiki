# MailService.AuthenticationMechanisms Property 
 

Gets the authentication mechanisms supported by the mail server.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public abstract HashSet<string> AuthenticationMechanisms { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The authentication mechanisms.

#### Implements
<a href="P_MailKit_IMailService_AuthenticationMechanisms">IMailService.AuthenticationMechanisms</a><br />

## Remarks
The authentication mechanisms are queried as part of the <a href="Overload_MailKit_MailService_Connect.htm">Connect</a> method.

## See Also


#### Reference
<a href="T_MailKit_MailService">MailService Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />