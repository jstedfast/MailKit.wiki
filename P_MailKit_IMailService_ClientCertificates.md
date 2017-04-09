# IMailService.ClientCertificates Property 
 

Get or set the client SSL certificates.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
X509CertificateCollection ClientCertificates { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/kb35z04f" target="_blank">X509CertificateCollection</a><br />The client SSL certificates.

## Remarks

Some servers may require the client SSL certificates in order to allow the user to connect.

This property should be set before calling <a href="M_MailKit_IMailService_Connect">Connect(String, Int32, SecureSocketOptions, CancellationToken)</a>.


## See Also


#### Reference
<a href="T_MailKit_IMailService">IMailService Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />