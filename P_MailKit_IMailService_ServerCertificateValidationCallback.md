# IMailService.ServerCertificateValidationCallback Property 
 

Get or sets a callback function to validate the server certificate.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
RemoteCertificateValidationCallback ServerCertificateValidationCallback { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms145054" target="_blank">RemoteCertificateValidationCallback</a><br />The server certificate validation callback function.

## Remarks

Gets or sets a callback function to validate the server certificate.

This property should be set before calling <a href="M_MailKit_IMailService_Connect">Connect(String, Int32, SecureSocketOptions, CancellationToken)</a>.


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
<a href="T_MailKit_IMailService">IMailService Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />