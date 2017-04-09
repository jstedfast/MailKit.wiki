# MailService.ClientCertificates Property 
 

Gets or sets the client SSL certificates.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public X509CertificateCollection ClientCertificates { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/kb35z04f" target="_blank">X509CertificateCollection</a><br />The client SSL certificates.

#### Implements
<a href="P_MailKit_IMailService_ClientCertificates">IMailService.ClientCertificates</a><br />

## Remarks

Some servers may require the client SSL certificates in order to allow the user to connect.

This property should be set before calling any of the <a href="Overload_MailKit_MailService_Connect.htm">Connect</a> methods.


## See Also


#### Reference
<a href="T_MailKit_MailService">MailService Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />