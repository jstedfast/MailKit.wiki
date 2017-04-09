# MailService.ServerCertificateValidationCallback Property 
 

Get or sets a callback function to validate the server certificate.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public RemoteCertificateValidationCallback ServerCertificateValidationCallback { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms145054" target="_blank">RemoteCertificateValidationCallback</a><br />The server certificate validation callback function.

#### Implements
<a href="P_MailKit_IMailService_ServerCertificateValidationCallback">IMailService.ServerCertificateValidationCallback</a><br />

## Remarks

Gets or sets a callback function to validate the server certificate.

This property should be set before calling any of the <a href="Overload_MailKit_MailService_Connect.htm">Connect</a> methods.


## Examples

**C#**<br />
``` C#
using (var client = new SmtpClient ()) {
    client.ServerCertificateValidationCallback = (s, c, h, e) => true;

    client.Connect ("smtp.gmail.com", 465, SecureSocketOptions.SslOnConnect);

    client.Authenticate ("username", "password");

    client.Send (message);

    client.Disconnect (true);
}
```


## See Also


#### Reference
<a href="T_MailKit_MailService">MailService Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />