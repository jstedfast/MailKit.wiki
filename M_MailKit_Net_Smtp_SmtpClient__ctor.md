# SmtpClient Constructor 
 

Initializes a new instance of the <a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public SmtpClient()
```


## Remarks
Before you can send messages with the <a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient</a>, you must first call one of the <a href="Overload_MailKit_Net_Smtp_SmtpClient_Connect.htm">Connect</a> methods. Depending on whether the SMTP server requires authenticating or not, you may also need to authenticate using one of the <a href="Overload_MailKit_Net_Smtp_SmtpClient_Authenticate.htm">Authenticate</a> methods.

## Examples

**C#**<br />
``` C#
public static void SendMessages (IList<MimeMessage> messages)
{
    using (var client = new SmtpClient ()) {
        client.Connect ("smtp.gmail.com", 465, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        foreach (var message in messages) {
            client.Send (message);
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient Class</a><br /><a href="Overload_MailKit_Net_Smtp_SmtpClient__ctor">SmtpClient Overload</a><br /><a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />